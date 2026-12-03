# Evolve ERP

### A Unified, Multi-Tenant Business Operations Platform

**Evolve ERP** is a full-stack enterprise operations platform built for creative agencies and service-based businesses. It brings HR, attendance, project management, task tracking, timesheets, payroll, finance, asset management, approvals, documents, and analytics into one unified workspace.

Designed with a focus on scalability, security, modularity, and user experience, Evolve ERP transforms fragmented business operations into a centralized, real-time management system.

Built with **React 19, TypeScript, Vite, Framer Motion, and Supabase**, the platform features a multi-tenant architecture, PostgreSQL-backed persistence, granular Row-Level Security (RLS), role-based access control, and real-time synchronization.

> **Built for scale:** Architected with a target capacity of up to **50,000 monthly active users (MAU)**, subject to infrastructure sizing, database optimization, and production load testing.

---

## Highlights

- **Multi-Tenant Architecture** — Isolated organizational workspaces with organization-scoped data access.
- **Real-Time Synchronization** — Changes made by team members propagate across connected clients through Supabase Realtime.
- **Enterprise-Grade Access Control** — Role-based permissions backed by PostgreSQL Row-Level Security.
- **Centralized Operations** — HR, finance, payroll, projects, attendance, and business administration in one platform.
- **Audit & Accountability** — Append-only activity logs tracking important organizational changes.
- **Indian Payroll Engine** — Configurable EPF, ESI, Professional Tax, TDS, incentives, and salary revisions.
- **Modular Architecture** — Independently organized business modules with centralized permission management.
- **Responsive Experience** — Desktop and mobile-friendly interfaces with smooth interactions and Framer Motion animations.
- **Demo-First Development** — Fully functional local demo mode with persistent data, even without Supabase configuration.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript |
| Build Tooling | Vite 6 |
| Routing | React Router |
| UI & Animations | Framer Motion |
| Backend / BaaS | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Authorization | PostgreSQL RLS, RBAC |
| Real-Time | Supabase Realtime |
| Local Persistence | localStorage |
| Data Synchronization | Snapshot-based diff synchronization |

---

## Architecture & Engineering

### 1. Multi-Tenant Database Architecture

Evolve ERP uses an organization-centric data model where each company operates within its own logically isolated workspace.

The architecture separates organizational identity, membership, business entities, and permissions.

Core database entities include:

- `organizations` — Organization profiles and configurable business settings.
- `org_members` — Authentication-to-organization membership mapping.
- `employees` — Employee records and organizational information.
- `departments` — Department and team structures.
- `attendance` — Attendance and work-hour records.
- `leave_requests` — Employee leave workflows.
- `corrections` — Attendance correction requests.
- `projects` — Project ownership, budgets, and team allocation.
- `tasks` — Task assignment and lifecycle management.
- `timesheets` — Time tracking and work logs.
- `payroll_runs` — Payroll processing and approvals.
- `expenses` / `incomes` — Financial transactions.
- `accounts` — Financial account management.
- `assets` — Organizational resource tracking.
- `company_documents` — Document storage and version management.
- `salary_revisions` — Compensation revision workflows.
- `activity_log` — Organizational audit history.

The schema is normalized across 15 core business tables, supported by organizational and audit infrastructure.

### 2. Security & Access Control

Security is enforced at both the application and database levels.

**PostgreSQL Row-Level Security (RLS)** ensures users can only access records belonging to their organization.

Key security implementations:

- Organization-scoped data isolation.
- Supabase Auth-based identity management.
- Membership validation through `SECURITY DEFINER` functions.
- Centralized permission definitions in `src/lib/permissions.ts`.
- Role-based module access and action restrictions.
- Protected administrative operations.
- Prevention of unauthorized role escalation.
- Last-administrator protection.
- Authenticated organization-joining workflows.

All database access policies use a dedicated membership check to avoid recursive RLS policy evaluation.

### 3. Real-Time Data Synchronization

Evolve ERP uses a lightweight snapshot-based synchronization architecture.

Instead of sending the entire application state after every mutation, the system:

1. Maintains a snapshot of the last-synchronized state.
2. Detects changes through state comparison.
3. Generates minimal data diffs.
4. Pushes database upserts and deletes to Supabase.
5. Debounces synchronization by approximately 700 ms.
6. Flushes pending changes when the browser tab becomes hidden.
7. Receives remote changes through Supabase Realtime.
8. Refetches updated workspace data for connected clients.

This approach reduces unnecessary data transfers and keeps the existing client-side business logic independent of the persistence layer.

Realtime subscriptions are enabled across the business tables.

### 4. Scalability Considerations

The platform is designed around an architecture that can be scaled as organizational adoption grows.

Key considerations include:

- Stateless frontend application architecture.
- PostgreSQL-backed centralized persistence.
- Multi-tenant data isolation.
- Efficient change-based synchronization.
- Debounced database writes.
- Modular business logic.
- Role-scoped data access.
- Realtime event-driven updates.
- Centralized permission management.

**Target scale: 50,000 monthly active users.**

Actual production capacity will depend on database connection management, query optimization, indexing, Realtime throughput, hosting resources, and workload characteristics. This target should be validated through concurrent-user and load-testing benchmarks before being treated as a verified capacity.

---

## Authentication & Organizational Onboarding

Evolve ERP supports two distinct onboarding workflows.

**1. Create an Organization**

- Users can register and create their own workspace.
- The creator automatically becomes the organization administrator.
- Initial employee records are generated.
- Default payroll and leave configurations are seeded.

**2. Join an Existing Organization**

- HR first registers the employee's email.
- The employee signs up using the matching email address.
- The application identifies the corresponding organization.
- The account is automatically linked to the employee record.
- Email-confirmation workflows are supported.

Invite links can be generated directly from employee profiles:

`/login?join=1&email=employee@example.com`

### Role-Based Access Control

Evolve ERP implements a hierarchical permission system.

| Role | Permissions |
| --- | --- |
| Administrator | Complete organizational control |
| HR | Employee management, attendance, leave, documents, payroll verification |
| Finance | Income, expenses, accounts, reimbursements, payroll verification |
| Manager | Team approvals, projects, tasks |
| Employee | Attendance, leave, assigned tasks, timesheets, own payslips and expenses |

Permissions are centrally defined and consistently applied throughout the application.

---

## Core Modules

### 1. Dashboard
Role-specific dashboards displaying organizational KPIs, pending approvals, financial summaries, project health, assigned tasks, and upcoming holidays.

### 2. HR & Employee Management
- Employee directory and profiles.
- Employee onboarding and exits.
- Department management.
- Salary revisions.
- Employee invite links.
- Organizational team management.

### 3. Attendance & Leave
- Check-in and check-out.
- Break tracking.
- Attendance calendar.
- Leave applications.
- Attendance correction requests.
- Approval workflows.

### 4. Work & Project Management
- Project creation and tracking.
- Budget management.
- Team allocation.
- Project health monitoring.
- Project-level organization.

### 5. Tasks & Timesheets
- Task assignment.
- Task lifecycle and status management.
- Time logging.
- Workload monitoring.
- Team productivity tracking.

### 6. Payroll Management
Indian payroll processing with configurable statutory components:

- Employees' Provident Fund (EPF).
- Employees' State Insurance (ESI).
- Professional Tax (PT).
- Tax Deducted at Source (TDS).
- Incentives and salary adjustments.
- Payroll verification and approvals.
- Employee payslips.

### 7. Finance & Expense Management
- Income and expense tracking.
- Reimbursement workflows.
- Financial accounts.
- Payment management.
- Profit and loss reporting.

### 8. Resources & Asset Management
- Asset registration.
- Employee asset assignment.
- Asset returns.
- Maintenance tracking.
- Resource records.

### 9. Approvals & Documents
- Centralized approval inbox.
- Leave, payroll, expense, and timesheet approvals.
- Company document repository.
- Document version management.

### 10. Reports & Analytics
Eight reporting modules with export functionality:

- CSV exports.
- Excel exports.
- PDF reports.

### 11. Organization Settings
- Organization profile.
- Team and role management.
- Payroll configuration.
- Approval thresholds.
- Leave policies.
- Holiday management.
- Activity logs.

---

## Notifications Centre

A centralized notification system that dynamically derives actionable items from workspace data.

Notifications include:

- Pending approvals assigned to the current user.
- Newly assigned tasks.
- Overdue tasks and upcoming deadlines.
- Salary revision requests.
- Approval and rejection decisions.

Features include:

- Per-user read states.
- Dismissible notifications.
- Persistent notification state.
- Direct navigation to relevant modules.

The notification centre works through existing application data without requiring a separate notification configuration system.

## Activity & Audit Logs

Evolve ERP maintains a structured activity history for organizational accountability.

Actions recorded include:

- Creation and modification of records.
- Submission and approval workflows.
- Rejections and deletions.
- Employee and department changes.
- Attendance and leave modifications.
- Project and task updates.
- Payroll and financial changes.
- Asset and document operations.
- Organization setting changes.

In Supabase mode, activity records are stored in an append-only `activity_log` table.

In demo mode, activity records are maintained in localStorage, capped at the newest 400 entries.

The application fetches the newest 400 audit entries in Supabase mode.

---

## Demo Mode & Persistence

Evolve ERP supports two operating modes.

| Feature | Demo Mode | Supabase Mode |
| --- | --- | --- |
| Authentication | Local demo accounts | Supabase Auth |
| Database | localStorage | PostgreSQL |
| Data persistence | Browser-local | Cloud-backed |
| Multi-tenancy | Demo organization | Organization-scoped |
| Realtime synchronization | No | Yes |
| Organizational onboarding | Disabled | Supported |
| Role switching | Demo role switching | Account-based roles |

Demo mode allows developers and evaluators to explore the complete application without configuring an external backend.

### Demo Organization

**Evolve Creative Agency**

Five preconfigured accounts are available:

| Role | Email |
| --- | --- |
| Admin | aarav@evolve.agency |
| HR | neha@evolve.agency |
| Finance | rohit@evolve.agency |
| Manager | rahul@evolve.agency |
| Employee | sneha@evolve.agency |

**Demo password:** `evolve`

The demo organization includes 13 employees, attendance records, projects, payroll information, and other sample business data.

---

## Getting Started

### Prerequisites

- Node.js
- npm
- A modern web browser

### Installation

```bash
git clone https://github.com/vicky-wick/evolv-erp.git
cd evolv-erp
npm install
npm run dev
```

Open the local development URL:

`http://localhost:5173`

### Available Scripts

```bash
npm run dev       # Start development server
npm run build     # Type-check and production build
npm run preview   # Preview production build
```

---

## Supabase Configuration

To enable cloud authentication, PostgreSQL persistence, multi-tenant workspaces, and realtime synchronization, configure Supabase.

Create a `.env` file using `.env.example`:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-publishable-or-anon-key
```

Apply the database migrations:

- `init_evolve_erp_schema`
- `fix_org_rls_recursion`
- `add_activity_log_and_join_flow`
- `restrict_join_rpc_to_authenticated`

Start the application:

```bash
npm run dev
```

Without these environment variables, the application automatically operates in local demo mode.

---

## Important Production Considerations

Before deploying for real organizational and payroll operations:

- Validate statutory payroll calculations with a qualified payroll professional.
- Configure production-grade Supabase backups and monitoring.
- Test RLS policies against multiple organizations and roles.
- Optimize indexes and frequently accessed database queries.
- Configure appropriate Realtime subscription limits.
- Implement and verify production load testing against the 50,000 MAU target.
- Review authentication, data retention, and operational security policies.

---

## Project Vision

Evolve ERP aims to make comprehensive business management accessible to growing service-based businesses without overwhelming them with complicated enterprise software.

The goal is simple:

**One workspace. Every operation. Complete visibility.**

Built with a product-first mindset, scalable architecture, and a focus on solving real operational problems.
