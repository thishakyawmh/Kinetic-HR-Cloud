# Kinetic HR Cloud

Kinetic HR Cloud is a cloud-native, multi-tenant Human Resources management platform designed to bring employee and HR workflows together with modern AI capabilities. The project combines a React web application with a TypeScript serverless backend and an Azure-oriented architecture for secure data handling, document processing, search, and AI-assisted HR support.

> **Project status:** This repository contains the application source, local development setup, and Azure architecture/infrastructure artifacts. Not every service shown in the target architecture is provisioned by the current Bicep template; see [Azure architecture and deployment notes](#azure-architecture-and-deployment-notes).

## What the platform is designed to support

- **Organization and tenant-aware HR management** with data partitioning by tenant.
- **Employee and account workflows**, with role-oriented areas for employees, managers, administrators, and platform operations.
- **Leave management**, including leave requests and leave balances.
- **Payroll document access**, including payslips and secure document storage.
- **HR policies** and policy-related workflows.
- **AI-assisted HR policy discovery and responses**, using retrieval-augmented generation (RAG) as described in the architecture.
- **Document processing** for uploaded HR materials, with Azure AI Document Intelligence in the target design.
- **Asynchronous workflows and notifications**, using messaging and communication services in the target design.

The exact functionality available in a running environment depends on its configuration and connected Azure services.

## Technology stack

### Frontend

- React 19 and TypeScript
- Vite for development and production builds
- React Router for client-side routing
- TanStack Query for server-state management
- React Hook Form and Zod for forms and validation
- Tailwind CSS, PostCSS, and `tailwind-merge` for styling utilities
- Lucide React for icons
- Oxlint for linting

### Backend

- Node.js 20+ and TypeScript
- Azure Functions v4 programming model
- Azure Cosmos DB NoSQL SDK
- Azure Blob Storage SDK
- JWT-based authentication utilities and `bcryptjs`

### Cloud and infrastructure

- Microsoft Azure
- Azure Resource Manager Bicep for infrastructure as code
- GitHub Actions configuration under `.github/`

## Azure architecture

The target architecture is multi-tenant, serverless, and event-driven. Tenant data is designed to be scoped using a `tenantId` partition key. The services below are part of the solution architecture; service availability and deployment depend on environment configuration.

| Azure service | Intended role |
| --- | --- |
| Azure Front Door with WAF | Global entry point, routing, and edge protection |
| Azure Static Web Apps | Hosting and delivery for the web frontend |
| Azure API Management | API gateway, policies, and request governance |
| Azure Functions v4 | Serverless API and event-driven backend compute |
| Azure Cosmos DB | Multi-tenant application data store |
| Azure Blob Storage | HR documents and other uploaded/generated files |
| Azure Service Bus | Asynchronous messaging and workflow decoupling |
| Azure OpenAI (GPT-4o) | AI-assisted HR experiences and policy responses |
| Azure AI Search | Search and retrieval for policy content and RAG workflows |
| Azure AI Document Intelligence | Extraction and analysis of uploaded documents |
| Azure Communication Services | Communication and notification workflows |
| Application Insights | Application telemetry, monitoring, and diagnostics |
| Azure Key Vault | Secrets and configuration protection |
| Microsoft Entra ID | Identity integration shown in the architecture and environment examples |

### Azure architecture and deployment notes

The `infra/architecture.md` document describes the intended end-to-end Azure design. The current `infra/main.bicep` template provisions a subset of that design, including Azure Cosmos DB, Storage Account/Blob Storage, Azure Functions, Azure AI Search, Application Insights with Log Analytics, and Key Vault. Services such as Front Door, Static Web Apps, API Management, Service Bus, Azure OpenAI, Document Intelligence, and Communication Services may require separate provisioning and configuration before their workflows are available.

Review and adapt infrastructure templates, access controls, region choices, pricing, and security settings for your own subscription before deploying. Architecture documents describe design intent and should not be treated as a guarantee of production readiness or a particular service-level objective.

## Repository structure

```text
.
├── backend/                 # TypeScript Azure Functions backend and local dev server
│   ├── src/                 # Functions, services, configuration, middleware, scripts
│   └── README.md            # Backend setup and Cosmos DB notes
├── frontend/                # React + TypeScript web application
│   └── src/                 # Pages, components, routes, services, and types
├── infra/                   # Azure Bicep template and architecture documentation
├── .env.example             # Example environment variable inventory
└── package.json             # Workspace-level convenience scripts
```

## Prerequisites

- Node.js 20 or later and npm
- Azure Functions Core Tools v4 (to run the Functions host)
- An Azure subscription and configured resources for any Azure-backed services you intend to use
- Optional: Azure Storage Emulator/Azurite for local Storage development

## Getting started

### 1. Install dependencies

Install dependencies for each application package:

```bash
npm --prefix frontend install
npm --prefix backend install
```

### 2. Configure the frontend

Create a local frontend environment file from the example:

```bash
cp frontend/.env.example frontend/.env
```

Set at least the API URL and the intended mock/live mode for your environment. The example uses mock services by default:

```dotenv
VITE_API_BASE_URL="http://localhost:7071/api"
VITE_USE_MOCK_SERVICES="true"
```

To use a live backend, set `VITE_USE_MOCK_SERVICES="false"` and point `VITE_API_BASE_URL` to the backend API. Configure identity and AI frontend variables only when the corresponding services and application flows are set up.

### 3. Configure the backend

Create local Functions settings from the checked-in example:

```bash
cp backend/local.settings.json.example backend/local.settings.json
```

Add the appropriate local or Azure resource values to `backend/local.settings.json`. Do not commit this file or put real credentials in source control. The backend setup guide documents the required Cosmos DB, Blob Storage, and JWT settings, as well as the expected database containers and partition keys.

For an Azure-backed local run, ensure the `KineticHR` Cosmos DB database and required containers exist and are configured consistently with the backend. The example configuration uses `/tenantId` for tenant-scoped containers; confirm the organization container's partition-key configuration against the deployed schema.

### 4. Run the application locally

Start the frontend and backend in separate terminals:

```bash
# Terminal 1 — frontend development server
npm run dev:frontend

# Terminal 2 — backend local development server
npm run dev:backend
```

The frontend is served by Vite (normally at `http://localhost:5173`). The backend local development server listens on port `7071` by default. To run the Azure Functions host itself, use:

```bash
cd backend
npm run start:func
```

The backend README also lists example local API routes, including organization authentication, login, leaves, employee, payroll payslip, and policy routes.

## Available scripts

Run these from the repository root unless noted otherwise:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the frontend Vite development server |
| `npm run dev:frontend` | Start the frontend Vite development server |
| `npm run dev:backend` | Build and start the backend local development server |
| `npm run build:frontend` | Type-check and build the frontend |
| `npm run build:backend` | Compile the backend TypeScript |
| `npm run build` | Build the frontend and backend |
| `npm --prefix frontend run lint` | Run Oxlint on the frontend |
| `npm --prefix frontend run preview` | Preview a production frontend build |
| `npm --prefix backend run seed` | Build and run the backend seed script |
| `npm --prefix backend run start:func` | Start the Azure Functions host from the backend directory |

The backend package currently has a placeholder `test` script; automated backend tests are not configured by that script.

## Infrastructure

The Bicep template is located at `infra/main.bicep`. Review its parameters and resource definitions before deploying. A typical deployment can be performed with Azure CLI after signing in and selecting the intended subscription:

```bash
az login
az account set --subscription <subscription-id>
az group create --name <resource-group> --location <azure-region>
az deployment group create \
  --resource-group <resource-group> \
  --template-file infra/main.bicep \
  --parameters environmentName=dev location=<azure-region>
```

This is an example command, not a complete production deployment. Verify the template, required permissions, resource availability, secrets, networking, costs, and any additional services needed by your environment before deployment.

## Configuration and security

- Use the `.env.example`, `frontend/.env.example`, and `backend/local.settings.json.example` files as templates; never commit populated local configuration files.
- Keep signing secrets, service keys, connection strings, and credentials in a secure secret store such as Azure Key Vault for deployed environments.
- Use least-privilege identities and access policies, HTTPS, and appropriate CORS settings.
- Treat employee records, payroll data, identity information, and uploaded documents as sensitive personal data. Apply applicable privacy, retention, access, and compliance requirements before using real data.
- Validate tenant authorization on every request and ensure data access is consistently scoped to the authenticated tenant; a partition key alone is not an authorization boundary.
- The checked-in examples contain placeholders and are not production credentials or a complete production security configuration.

## Documentation

- [Backend setup and local development](backend/README.md)
- [Azure solution architecture](infra/architecture.md)
- [Azure infrastructure template](infra/main.bicep)
- [Frontend environment example](frontend/.env.example)
- [Root environment variable example](.env.example)

## Contributing

Contributions are welcome. Before opening a pull request, please:

1. Keep changes focused and explain the motivation.
2. Run the relevant frontend/backend build and lint checks.
3. Avoid committing secrets, local settings, or real employee data.
4. Update documentation when changing setup steps, configuration, or cloud architecture.

## License

No license is specified in this repository. Unless a license is added, reuse and redistribution permissions are not explicitly granted.
