Video snimak korišćenja aplikacije ([loom](https://www.loom.com/share/b49ae4f72a0a4487ab1828a9beaa011c))

# HOTEL MANAGEMENT – DEPLOY & CI/CD VODIČ

Ovaj dokument služi kao centralni vodič za:

1. Prvo podizanje platforme u AWS-u
2. Konfiguraciju GitHub Actions promenljivih (Variables & Secrets)
3. Pokretanje automatizovanih CI/CD workflow-a
4. Kada koristiti automatski a kada ručni deploy
5. Redosled deploy-a i troubleshooting napomene

Dokument je napisan tako da osobа koja prvi put pristupa kodu može samostalno da pokrene sistem.


***

## 1. ARHITEKTURA SISTEMA

Sistem je cloud-native hotel management platformа bazirana na AWS-u.

### Backend servisi:

- **Booking servis** – Aurora PostgreSQL + RDS Proxy
- **User servis** – Aurora PostgreSQL + Cognito
- **Property servis** – DynamoDB + S3 assets bucket
- **Notification servis** – EventBridge + SES email notifikacije

### API sloj:

- **Guest BFF**
- **Host BFF**

FastAPI Lambde iza API Gateway-a.

### Frontend:

- Guest UI (S3 + CloudFront)
- Host UI (S3 + CloudFront)
- Auth UI (S3 + CloudFront)

### Deljena infrastruktura:

- EventBridge bus
- Cognito user pool + hosted UI
- RDS Proxy + Aurora baza
- AWS Location Place Index
- SES

Sve infra komponente su definisane kroz CDK stack-ove u `infra/` folderima.


***


# 2. PREDUSLOVI

Pre podizanja sistema neophodno je:

### Sistem / alati
 AWS nalog sa admin pristupom  
 AWS CLI podešen (`aws sts get-caller-identity`)  
 Node 18+, npm  
 Python 3.11 + pip  
 AWS CDK v2 instaliran:

```bash
npm install -g aws-cdk
```

#AWS servisi koje moraš pripremiti ručno

 SES 
 Cognito User Pool + Hosted UI + App Client ID
 Aurora PostgreSQL + RDS Proxy
 hotel-management-database-prod secret u Secrets Manager 
 VPC + privatni subnetovi + NAT gateway
 AWS Location Place Index
 EventBridge Bus hotel-event-bus-prod
 IAM rola GitHubActionsRole za GitHub OIDC deployment


## 3. PRVO PODEŠAVANJE AWS OKRUŽENJA

Ovaj deo se radi samo jednom po environmentu (int/prod).

# 3.1 VPC

AWS Console → VPC

Create VPC / VPC and more

Minimum 2 AZ + jedan public i private subnet

NAT Gateway u public subnetu

Sačuvaj VPC ID

# 3.2 Security Group za bazu

AWS Console → EC2 → Security Groups

Create SG

Inbound rule: PostgreSQL (5432) → Source Lambda SG ili VPC CIDR

Sačuvaj SG ID

# 3.3 Aurora PostgreSQL + Secrets Manager

AWS Console → RDS → Create Database

Engine: Aurora PostgreSQL

Cluster u private subnetovima

Nakon kreiranja otvori Secrets Manager

Kreiraj / preimenuj secret:

hotel-management-database-prod

Sadržaj mora imati:

{
  "username": "...",
  "password": "...",
  "host": "...",
  "port": "5432",
  "dbname": "..."
}

# 3.4 RDS Proxy

AWS Console → RDS → Proxies → Create

Poveži sa Aurora klasterom

Uključi IAM auth

Role: Permissions za Secrets Manager GetSecretValue

Sačuvaj:

 Proxy endpoint hostname
 Role ARN

# 3.5 Cognito User Pool + Hosted UI

AWS Console → Cognito → Create user pool

Omogući Hosted UI

Kreiraj App Client (no secret)

Sačuvaj:

 USER_POOL_ID
 APP_CLIENT_ID
 Hosted UI domain

# 3.6 EventBridge bus

AWS → EventBridge → Create event bus

Naziv: hotel-event-bus-prod

# 3.7 AWS Location Place Index

AWS → Location Service → Place Indexes → Create

Naziv: HotelManagementPlaceIndex

# 3.8 SES

AWS SES → Verify sender email

# 3.9 PayPal credentials

Sačuvaj:

 PAYPAL_CLIENT_ID
 PAYPAL_CLIENT_SECRET
 PAYPAL_BASE_URL

## 4. ŠTA TREBA IZMENITI U KODU

U CDK kodu postoje hardkodovane vrednosti koje treba da se izmene:

AWS account i region (infra/app.py fajlovi)

VPC ID & DB SG ID (booking/user API stackovi)

RDS Proxy role ARN & endpoint

Cognito User Pool ID & App Client ID (user service / BFF stackovi)

EventBridge bus name

SES sender email

AWS Location Place Index naziv

## 5. GITHUB REPO KONFIGURACIJA

Repo koristi GitHub Actions + OIDC za deploy.

U GitHub-u otvori:

Settings → Secrets and Variables → Actions

Postoje 2 tipa vrednosti koje treba dodati:

# 5.1 VARIABLES
INT okruženje

Dodaj:

COGNITO_API_DOMAIN_INT
COGNITO_USER_POOL_ID_INT
COGNITO_APP_CLIENT_ID_INT
USER_API_BASE_INT
HOST_API_BASE_INT
GUEST_API_BASE_INT
GUEST_UI_URL_INT
HOST_UI_URL_INT
AUTH_UI_URL_INT
PAYPAL_CLIENT_ID
PAYPAL_BASE_URL

PROD okruženje

Dodaj iste vrednosti sa sufiksom _PROD:

COGNITO_API_DOMAIN_PROD
COGNITO_USER_POOL_ID_PROD
COGNITO_APP_CLIENT_ID_PROD
USER_API_BASE_PROD
HOST_API_BASE_PROD
GUEST_API_BASE_PROD
GUEST_UI_URL_PROD
HOST_UI_URL_PROD
AUTH_UI_URL_PROD

# 5.2 SECRETS
PAYPAL_CLIENT_SECRET

# 5.3. Kada još ne postoje API i UI URL-ovi (prvi deploy)

Pri prvom podizanju sistema ne postoje još:

USER_API_BASE_INT, HOST_API_BASE_INT, GUEST_API_BASE_INT

GUEST_UI_URL_INT, HOST_UI_URL_INT, AUTH_UI_URL_INT

i odgovarajuće PROD varijante

Zato se inicijalni deploy radi u dve faze:

Prvo se deploy-uju samo backend servisi i BFF-ovi, da bi se automatski kreirali API Gateway endpoint-i.

Iz AWS konzole se preuyimaju stvarne URL-ove i upisuješ ih u GitHub Variables.

Tek zatim se radi build/deploy UI-eva koji koriste te URL-ove.

Za prvi deploy je dovoljno da su:

podešeni AWS kredencijali,

postoje sve ostale Variables i Secrets (Cognito, PayPal, itd.),

ali *_API_BASE_* i *_UI_URL_* mogu se privremeno ostaviti prazne ili sa placeholder vrednostima, jer ih backend CDK deploy ne koristi.

## 6. GITHUB WORKFLOW-I — KAKO SE POKREĆU I KADA IH KORISTITI

Repo ima 4 ključna CI/CD workflow-a:

# 6.1 Deploy CDK (Manual)

Pokreće deploy backend servisa i BFF-ova.

Kako pokrenuti:

GitHub repo → tab Actions

Sa leve strane izaberi Deploy CDK (Manual)

Klikni Run workflow

Izaberi branch (obično main)

environment:

int za int

prod za produkciju

components (opciono):

prazno = deploy svih servisa i BFF-ova

ili lista npr:
services/booking_service,services/user_service

Kada koristiti:

 kad praviš backend/service promene
 kad redeploy-uješ samo jedan servis
 posle prvog AWS setup-a pre UI deploy-a
 kada menjaš CDK infra kod

# 6.2 Deploy Auth UI
# 6.3 Deploy Guest UI
# 6.4 Deploy Host UI

Svi rade po istom principu:

Workflow se pokreće automatski:

 kada pull request izmeni UI direktorijum
 kada push na main izmeni UI direktorijum
 prvo deploy u INT → zatim u PROD

Workflow se može pokrenuti ručno:

Actions tab

Izaberi:

Deploy Auth UI

Deploy Guest UI

Deploy Host UI

Run workflow

Izaberi int/prod

Kada koristiti ručno pokretanje:

 posle promene GitHub Variables (API URL, Cognito, UI URLs)
 ako CloudFront cache traži redeploy
 ako CDK deploy ne dirа UI ali UI mora da se osveži

## 7. PREPORUČENI PRVI DEPLOY
# 7.1 Faza 0 — AWS foundation setup

U ovoj fazi kreiraš sve AWS resurse iz poglavlja 3.

# 7.2 Faza 1 — Deploy backend-a (INT)

Podesavanje GitHub Variables (Cognito, PayPal, itd.)

NE popunjavati API BASE i UI URL vrednosti još uvek

Pokrenuti Workflow 

Deploy CDK (Manual)
environment = int
components = prazno (deploy svih servisa)


Sačekati uspešan deploy

U AWS API Gateway konzoli pronaći:

URL user API-ja

URL guest BFF-a

URL host BFF-a

Upisati ih u GitHub Variables:

USER_API_BASE_INT
GUEST_API_BASE_INT
HOST_API_BASE_INT

7.3 Faza 2 — Deploy UI-eva (INT)

Pokreni:

Deploy Auth UI

Deploy Guest UI

Deploy Host UI

(automatski ili ručno)

Posle deploy-a UI-eva, iz CloudFront-a preuzeti URL-ove:

AUTH_UI_URL_INT
HOST_UI_URL_INT
GUEST_UI_URL_INT


Upisati ih u GitHub Variables.

7.4 Faza 3 — Ponovi isto za PROD

Deploy CDK (Manual) → environment prod

Uzeti API endpoint-e iz API Gateway konzole i upisati ih u:

USER_API_BASE_PROD
HOST_API_BASE_PROD
GUEST_API_BASE_PROD


Deploy UI workflow-e za PROD

U CloudFront konzoli uzeti UI URL-ove i upisati u:

AUTH_UI_URL_PROD
HOST_UI_URL_PROD
GUEST_UI_URL_PROD