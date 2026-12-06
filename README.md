# GovPilot OS

**GovPilot OS** is a full-stack digital platform for managing **government–startup innovation pilots**, procurement challenges, expert evaluations, and pilot KPI tracking.

- **Live Deployment:** [gov-pilot-os.vercel.app](https://gov-pilot-os.vercel.app)

---

## Key Features

- **Role-Based Access & Authentication:** JWT-authenticated workflows for **Government Officers**, **Startups**, **Expert Evaluators**, and **Admins** (`bcryptjs` password hashing).
- **Challenge Management (`/api/challenges`):** Publish and manage government problem statements and innovation challenges.
- **Startup Proposals (`/api/proposals`):** Submit, review, and track startup proposals against open challenges.
- **Expert Evaluations (`/api/evaluations`):** Structured technical review and scoring by independent evaluators.
- **Pilot Execution & KPIs (`/api/pilots`, `/api/kpis`):** Monitor active pilots, milestones, and performance metrics.
- **AI Assistance & Admin Controls (`/api/ai`, `/api/admin`, `/api/government`):** Dedicated API modules for AI-assisted workflows, government dashboards, and platform administration.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| **Backend** | Node.js (>=18.18), Express 4, `jsonwebtoken`, `bcryptjs`, `cors` |
| **Data Layer** | Seeded in-memory store (`backend/db/store.js`) + PostgreSQL schema (`backend/db/schema_postgres.sql`) |
| **Deployment** | Vercel (`vercel.json`, `api/index.js`) & Render (`render.yaml`) |

---

## Project Structure

```text
GovPilot-OS/
├── api/
│   └── index.js                # Vercel serverless Express entry point
├── backend/
│   ├── index.js                # Express server & API route mounting
│   ├── db/
│   │   ├── schema.js           # Data schema definitions
│   │   ├── schema_postgres.sql # PostgreSQL DDL schema
│   │   ├── seed.js             # Demo seed dataset
│   │   └── store.js            # In-memory store
│   ├── middleware/             # Auth & request middleware
│   └── routes/                 # auth, government, challenges, proposals, evaluations, pilots, kpis, admin, ai
├── frontend/
│   ├── .env.example            # Frontend environment template
│   └── src/
│       ├── app/                # Next.js App Router pages & error boundaries
│       ├── components/         # UI components
│       └── lib/                # API client & helpers
├── package.json                # Root workspace scripts & backend dependencies
├── render.yaml                 # Render deployment blueprint
└── vercel.json                 # Vercel Next.js build configuration
```

---

## Getting Started

### Prerequisites
- Node.js `>= 18.18.0`
- npm `>= 9.0.0`

### 1. Install Dependencies
Installing from the root automatically installs frontend workspace dependencies via `postinstall`:
```bash
npm install
```

### 2. Configure Environment
Copy `frontend/.env.example` to `frontend/.env.local` and adjust as needed:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_USE_MOCK=false
```

### 3. Run Locally
Run both the Express backend (`http://localhost:5000`) and Next.js frontend concurrently:
```bash
npm run dev
```

Or run them separately:
```bash
npm run dev:server   # Express backend
npm run dev:web      # Next.js frontend
```

### Production Build
```bash
npm run build
npm start
```

---

## Demo Accounts (Seeded)

The backend initializes with seeded demo accounts for quick testing:

| Role | Email | Password |
|---|---|---|
| **Government Officer** | `officer@govpilot.gov` | `password123` |
| **Startup** | `startup@innovate.ai` | `password123` |
| **Expert Evaluator** | `expert@university.edu` | `password123` |
| **Admin** | `admin@govpilot.gov` | `password123` |
