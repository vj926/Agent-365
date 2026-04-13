# Agent 365 CLI — Complete Setup & Publishing Guide

> **Author**: Generated from live session  
> **Date**: April 13, 2026  
> **CLI Version**: `a365 v1.1.132-preview`  
> **Environment**: M365 Demo Tenant (`M365t09313528.onmicrosoft.com`)

---

## 📋 Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Install Agent 365 CLI](#2-install-agent-365-cli)
3. [Create Entra App Registration](#3-create-entra-app-registration)
4. [Configure Azure CLI & Login](#4-configure-azure-cli--login)
5. [Initialize Agent 365 Config](#5-initialize-agent-365-config)
6. [Setup Azure Infrastructure](#6-setup-azure-infrastructure)
7. [Setup Agent Blueprint](#7-setup-agent-blueprint)
8. [Setup Permissions](#8-setup-permissions)
9. [Deploy Agent to Azure](#9-deploy-agent-to-azure)
10. [Create Agent Instance](#10-create-agent-instance)
11. [Publish to Microsoft 365](#11-publish-to-microsoft-365)
12. [Send Email via Agent Identity](#12-send-email-via-agent-identity)
13. [Architecture Overview](#13-architecture-overview)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Prerequisites

Before starting, ensure you have:

| Requirement | Version | Notes |
|-------------|---------|-------|
| **.NET SDK** | 8.0+ | Required runtime for Agent 365 CLI |
| **Azure CLI** | Latest | For Azure resource management |
| **PowerShell** | 6.0+ | Required on Windows |
| **Copilot Subscription** | Active | For Agent 365 features |
| **M365 Tenant** | Active | Demo or production tenant |
| **Azure Subscription** | Active | For hosting the agent web app |

### Verify .NET Installation
```powershell
dotnet --list-runtimes
```
Expected output: `Microsoft.NETCore.App 8.0.x` or higher

---

## 2. Install Agent 365 CLI

Agent 365 CLI is a .NET global tool available on NuGet (preview).

```powershell
dotnet tool install --global Microsoft.Agents.A365.DevTools.Cli --prerelease
```

### Verify Installation
```powershell
a365 -h
```

### Available Commands
| Command | Purpose |
|---------|---------|
| `a365 config init` | Interactive setup wizard |
| `a365 setup all` | Full environment setup |
| `a365 setup infrastructure` | Create Azure resources |
| `a365 setup blueprint` | Create Agent Identity Blueprint |
| `a365 setup permissions mcp` | Configure MCP permissions |
| `a365 setup permissions bot` | Configure Bot API permissions |
| `a365 create-instance` | Create agent user identity |
| `a365 deploy` | Deploy agent to Azure App Service |
| `a365 publish` | Package agent for M365 Admin Center |
| `a365 cleanup` | Remove all resources |

---

## 3. Create Entra App Registration

The CLI requires a **custom client app registration** in your Entra ID tenant with specific delegated permissions.

### Steps
1. Go to 👉 [entra.microsoft.com](https://entra.microsoft.com)
2. Sign in as your **tenant admin**
3. Navigate to **App registrations** → **New registration**
4. Enter:
   - **Name**: `Agent365-CLI-ClientApp` (or any name)
   - **Supported account types**: Single tenant
   - **Redirect URI**: `Public client/native` → `http://localhost:8400/`
5. Click **Register**
6. Copy the **Application (client) ID** (NOT Object ID)

### Required API Permissions (DELEGATED only)
Go to **API permissions** → **Add a permission** → **Microsoft Graph** → **Delegated**:

| Permission | Purpose |
|-----------|---------|
| `Application.ReadWrite.All` | Manage app registrations |
| `AgentIdentityBlueprint.ReadWrite.All` | Create/manage blueprints |
| `AgentIdentityBlueprint.UpdateAuthProperties.All` | Update auth properties |
| `AgentIdentityBlueprint.AddRemoveCreds.All` | Manage credentials |
| `DelegatedPermissionGrant.ReadWrite.All` | Manage permission grants |
| `Directory.Read.All` | Read directory data |
| `User.ReadWrite.All` | Manage users |

> ⚠️ **CRITICAL**: Add ALL as **Delegated** permissions (NOT Application permissions)

After adding all permissions, click **"Grant admin consent"**.

---

## 4. Configure Azure CLI & Login

### Login to Your Demo/M365 Tenant (Device Code Flow)
```powershell
az login --tenant <YOUR-TENANT-ID> --use-device-code --allow-no-subscriptions
```
- Open [https://login.microsoft.com/device](https://login.microsoft.com/device)
- Enter the displayed code
- Sign in as your tenant admin account

### Register Required Azure Resource Providers
For new Azure subscriptions, register these providers:
```powershell
az provider register --namespace Microsoft.Web --subscription <SUBSCRIPTION-ID>
az provider register --namespace Microsoft.Storage --subscription <SUBSCRIPTION-ID>
az provider register --namespace Microsoft.ManagedIdentity --subscription <SUBSCRIPTION-ID>
```

### Verify Registration
```powershell
az provider show --namespace Microsoft.Web --query "registrationState" -o tsv
# Expected: Registered
```

---

## 5. Initialize Agent 365 Config

### Create a .NET Project (Required for detection)
```powershell
mkdir C:\MyAgent365
cd C:\MyAgent365
dotnet new webapi --framework net8.0
```

### Run Config Wizard
```powershell
a365 config init
```

The wizard will prompt for:

| Prompt | Example Value | Notes |
|--------|--------------|-------|
| **Client App ID** | `f82f194f-710a-4ffc-8ba1-282344b648ce` | From Step 3 |
| **Agent Name** | `Agent365Test` | Your agent name |
| **Deployment Path** | `C:\MyAgent365` | .NET project folder |
| **Resource Group** | `vijnukala-agent365-rg` | Press Enter for default |
| **Create Web App?** | `Y` | Yes |
| **App Service Plan** | `vijnukala-agent365-rg-plan` | Press Enter for default |
| **Region** | `australiaeast` | Choose low-traffic region |
| **SKU** | `F1` (Free) | For dev/test |
| **Manager Email** | `admin@M365t09313528.onmicrosoft.com` | Tenant admin |
| **Custom Permissions** | `N` | Skip for basic setup |

### Config File Location
```
C:\Users\<username>\a365.config.json
```

### Key Config Settings
```json
{
  "tenantId": "98430660-2a7e-4e6b-b49c-800a8ba8b657",
  "subscriptionId": "bbdbea66-45a5-4938-b265-d10f9ebc51dd",
  "resourceGroup": "vijnukala-agent365-rg",
  "location": "australiaeast",
  "clientAppId": "f82f194f-710a-4ffc-8ba1-282344b648ce",
  "appServicePlanSku": "F1",
  "webAppName": "agent365test-vjn-webapp",
  "agentUserPrincipalName": "agent365test@M365t09313528.onmicrosoft.com"
}
```

---

## 6. Setup Azure Infrastructure

Creates Resource Group, App Service Plan, and Web App in Azure.

```powershell
a365 setup infrastructure
```

### What it creates
| Resource | Name | Notes |
|----------|------|-------|
| Resource Group | `vijnukala-agent365-rg` | Container for all resources |
| App Service Plan | `vijnukala-agent365-rg-pla` | F1 Free tier |
| Web App | `agent365test-vjn-webapp` | Globally unique name required |
| Managed Identity | Auto-assigned | For secure Azure access |

> ⚠️ **Web App names must be globally unique** across all Azure subscriptions.  
> If name is taken, update `webAppName` in `a365.config.json` and retry.

> ⚠️ **Quota issues**: New subscriptions may have 0 quota. Try different regions:
> `eastus` → `westus2` → `australiaeast`

---

## 7. Setup Agent Blueprint

Creates the **Agent Identity Blueprint** in Microsoft Entra ID.

```powershell
a365 setup blueprint
```

### What it creates
- **Agent Identity Blueprint** (Entra app registration of type `AgentIdentityBlueprint`)
- **Federated Identity Credential** (FIC) for token exchange
- **Inheritable permissions** for Microsoft Graph (Mail, Chat, Teams, Files)
- **Client secret** for Blueprint authentication

### Generated Config
After completion, `a365.generated.config.json` is created with:
- `agentBlueprintId` — Blueprint object ID
- `agentBlueprintClientSecret` — Client secret (save securely!)
- `AgenticAppId` — Agent Identity app ID

---

## 8. Setup Permissions

### MCP Server Permissions
```powershell
a365 setup permissions mcp
```
Configures:
- Agent 365 Tools MCP server access
- `McpServersMetadata.Read.All` scope

### Bot API Permissions
```powershell
a365 setup permissions bot
```
Configures:
- Messaging Bot API (`Authorization.ReadWrite`, `user_impersonation`)
- Observability API (`Agent365.Observability.OtelWrite`)
- Power Platform API (`Connectivity.Connections.Read`)

### Run All Setup Steps at Once
```powershell
a365 setup all                      # Full setup including infrastructure
a365 setup all --skip-infrastructure # Skip if Azure resources already exist
```

---

## 9. Deploy Agent to Azure

Builds and publishes the .NET project to Azure App Service.

```powershell
a365 deploy
```

### Deployment Steps (automated)
1. Detect environment (DotNet)
2. Validate .NET SDK
3. Build & publish project
4. Create Oryx manifest
5. Convert `.env` to Azure App Settings
6. Create deployment package (`app.zip`)
7. Upload to Azure Web App via Kudu

### Verify Deployment
```
https://agent365test-vjn-webapp.azurewebsites.net
```

---

## 10. Create Agent Instance

Creates the **agent user identity** — a digital worker account in your tenant.

```powershell
a365 create-instance
```

### What it creates
| Component | Value |
|-----------|-------|
| **Agent Identity** | App registration for the agent |
| **Agent User** | `agent365test@M365t09313528.onmicrosoft.com` |
| **Graph Permissions** | Mail, Teams, Files, SharePoint |
| **appsettings.json** | Updated with agent config |

### Agent User Details (Example)
```
Agent Identity ID : 83f54103-67e2-45fb-b83a-1c84bb82a270
Agent User ID     : 0d601eb1-ccaf-4590-94fd-dba7649e1475
Agent UPN         : agent365test@M365t09313528.onmicrosoft.com
```

> ⚠️ Assign an **Exchange Online license** to the agent user in M365 Admin Center  
> to enable mailbox and email capabilities.

---

## 11. Publish to Microsoft 365

Packages the agent for upload to Microsoft 365 Admin Center.

```powershell
a365 publish
```

### What it generates
```
MyAgent365\manifest\
├── manifest.json                    # Teams/M365 app manifest
├── agenticUserTemplateManifest.json # Agent identity template
├── color.png                        # App icon (192x192)
├── outline.png                      # Outline icon (32x32)
└── manifest.zip                     # Upload package
```

### Customize manifest.json Before Packaging
```json
{
  "name": {
    "short": "MyAgent",        // 30 chars max
    "full": "My Agent 365"
  },
  "description": {
    "short": "AI agent for M365.",
    "full": "Detailed description of agent capabilities."
  },
  "version": "1.0.0"          // Increment for updates
}
```

> ⚠️ When re-uploading, always **increment the version number** (e.g., `1.0.0` → `1.0.1`)

### Upload to M365 Admin Center
1. Go to 👉 [https://admin.microsoft.com/#/copilot/agents](https://admin.microsoft.com/#/copilot/agents)
2. Click **"Upload custom agent"**
3. Select `manifest.zip`
4. Verify agent name & icon → **Next**
5. Assign users: **Just me** (testing) or **Entire org** → **Next**
6. Review permissions → **Next**
7. Click **"Finish deployment"** ✅

---

## 12. Send Email via Agent Identity

Use the agent identity to send emails via Microsoft Graph API.

### Get Access Token (PowerShell)
```powershell
$tenantId     = "98430660-2a7e-4e6b-b49c-800a8ba8b657"
$clientId     = "6383c9ae-6422-4f30-b14e-7b3ca6334b5d"  # Blueprint App ID
$clientSecret = "<from a365.generated.config.json>"
$agentUserId  = "0d601eb1-ccaf-4590-94fd-dba7649e1475"

$tokenBody = @{
    client_id     = $clientId
    client_secret = $clientSecret
    scope         = "https://graph.microsoft.com/.default"
    grant_type    = "client_credentials"
}
$token = (Invoke-RestMethod -Method Post `
    -Uri "https://login.microsoftonline.com/$tenantId/oauth2/v2.0/token" `
    -Body $tokenBody).access_token
```

### Send Email via Graph API
```powershell
$headers = @{
    Authorization = "Bearer $token"
    "Content-Type" = "application/json"
}

$email = @{
    message = @{
        subject = "Hello from Agent365!"
        body = @{
            contentType = "HTML"
            content = "<p>Sent by your Agent 365 digital worker.</p>"
        }
        toRecipients = @(@{
            emailAddress = @{ address = "recipient@example.com" }
        })
    }
    saveToSentItems = $true
} | ConvertTo-Json -Depth 10

Invoke-RestMethod -Method Post `
    -Uri "https://graph.microsoft.com/v1.0/users/$agentUserId/sendMail" `
    -Headers $headers -Body $email
```

> ⚠️ **Prerequisite**: Agent user must have an **Exchange Online license** assigned  
> in M365 Admin Center → Users → Active users → Licenses tab

---

## 13. Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                   Microsoft Entra ID                     │
│                                                          │
│  ┌──────────────────┐    ┌──────────────────────────┐   │
│  │  Client App Reg  │    │  Agent Identity Blueprint │   │
│  │  (CLI Auth)      │    │  (Digital Worker ID)      │   │
│  │  f82f194f-...    │    │  6383c9ae-...             │   │
│  └──────────────────┘    └──────────────────────────┘   │
│                                    │                     │
│                          ┌─────────▼──────────┐         │
│                          │   Agent User        │         │
│                          │   agent365test@...  │         │
│                          └────────────────────┘         │
└─────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
    ┌──────────────┐  ┌─────────────┐  ┌──────────────┐
    │  Azure App   │  │  Microsoft  │  │   M365 Admin │
    │  Service     │  │  Graph API  │  │   Center     │
    │  (Web App)   │  │  (Mail,     │  │   (Published │
    │              │  │  Teams,etc) │  │    Agent)    │
    └──────────────┘  └─────────────┘  └──────────────┘
```

### Key IDs (Session Example)
| Component | ID |
|-----------|---|
| Tenant | `98430660-2a7e-4e6b-b49c-800a8ba8b657` |
| Client App | `f82f194f-710a-4ffc-8ba1-282344b648ce` |
| Blueprint | `6383c9ae-6422-4f30-b14e-7b3ca6334b5d` |
| Agent Identity | `83f54103-67e2-45fb-b83a-1c84bb82a270` |
| Agent User | `0d601eb1-ccaf-4590-94fd-dba7649e1475` |
| Web App URL | `https://agent365test-vjn-webapp.azurewebsites.net` |

---

## 14. Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `CONFIG_NOT_FOUND` | No `a365.config.json` | Run `a365 config init` |
| `Client app not found in tenant` | Wrong tenant in Azure CLI | Login with correct tenant account |
| `MissingSubscriptionRegistration` | Azure provider not registered | Run `az provider register --namespace Microsoft.Web` |
| `Quota limit reached` | New subscription has 0 quota | Try different region in `a365.config.json` |
| `Web app name already taken` | Name not globally unique | Update `webAppName` in `a365.config.json` |
| `MailboxNotEnabledForRESTAPI` | No Exchange license on agent user | Assign M365 license in Admin Center |
| `Must upload newer version` | Same version already uploaded | Increment `version` in `manifest.json` |
| `Could not detect project` | Empty deployment folder | Create .NET project: `dotnet new webapi` |

---

## Quick Reference — Full Setup Commands

```powershell
# 1. Install CLI
dotnet tool install --global Microsoft.Agents.A365.DevTools.Cli --prerelease

# 2. Login to your tenant
az login --tenant <TENANT-ID> --use-device-code --allow-no-subscriptions

# 3. Register Azure providers (new subscriptions only)
az provider register --namespace Microsoft.Web
az provider register --namespace Microsoft.Storage
az provider register --namespace Microsoft.ManagedIdentity

# 4. Create .NET project
mkdir MyAgent365 && cd MyAgent365
dotnet new webapi --framework net8.0

# 5. Initialize config
a365 config init

# 6. Full setup
a365 setup infrastructure
a365 setup blueprint
a365 setup permissions mcp
a365 setup permissions bot

# 7. Deploy
a365 deploy

# 8. Create agent user
a365 create-instance

# 9. Publish to M365
a365 publish
# Upload manifest.zip to: https://admin.microsoft.com/#/copilot/agents
```

---

*Generated from live Agent 365 CLI setup session | April 13, 2026*
