# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — Start Vite dev server
- `npm run build` — Production build
- `npm run lint` — ESLint (flat config, JS/JSX only)
- `npm run preview` — Preview production build

There is **no test framework** (no test script or test files). Verify changes with `npm run lint`, `npm run build`, and by exercising the flow in the browser at http://localhost:5173.

### Windows setup notes

- Node is installed at `D:\Program Files\nodejs`. If `node`/`npm` are not found, the shell was opened before Node was added to PATH: restart VS Code.
- If PowerShell refuses `npm.ps1` ("running scripts is disabled"), use `npm.cmd` or set `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

### Test accounts

Hard-coded in `DUMMY_USERS` in `src/context/AuthContext.jsx` (the login form matches on email + password; role comes from the account):

| Role | Email | Password |
|---|---|---|
| Job seeker | `jobseeker@email.com` | `jobseeker123` |
| Job seeker | `candidate@email.com` | `candidate123` |
| Employer | `employer@company.com` | `employer123` |
| Employer | `hr@startup.com` | `hr123` |
| Admin | `admin@portal.com` | `admin123` |

Users created via Register are always `ROLE_JOB_SEEKER` and stored in `registeredUsers`. To reset all app state, clear the site's localStorage in browser DevTools.

## Repository Structure

```
job-portal-ui/
├── public/               # Static assets (favicons, company logos)
├── src/
│   ├── components/       # Reusable UI components (Navbar, Footer, Layout, ProtectedRoute, etc.)
│   ├── context/          # Core React contexts: AuthContext, JobContext, ThemeContext
│   ├── contexts/         # Data-fetching contexts: JobsDataContext, CompaniesContext
│   ├── data/             # mockData.js — all seed data (jobs, companies, users)
│   ├── pages/            # Route-level page components
│   │   └── admin/        # Admin-only pages (Dashboard, CompanyManagement, etc.)
│   ├── services/         # Simulated async API service functions
│   ├── utils/            # Shared utilities (delay.js)
│   ├── App.jsx           # Root component — router + provider tree
│   ├── main.jsx          # Entry point
│   └── index.css         # Global styles (Tailwind imports)
├── eslint.config.js      # ESLint flat config
├── vite.config.js        # Vite configuration
└── index.html            # HTML entry point
```

**Where to look:**

- Adding a new page → `src/pages/` + register route in `App.jsx`
- Shared UI → `src/components/`
- Auth logic → `src/context/AuthContext.jsx`
- Job/application logic → `src/context/JobContext.jsx`
- Mock data changes → `src/data/mockData.js`
- API simulation → `src/services/`

## Git Conventions

### Branching

```
feature/add-job-filter-sidebar         # New features
fix/employer-route-redirect-loop       # Bug fixes
docs/update-readme                     # Documentation only
chore/upgrade-dependencies             # Maintenance, tooling
refactor/simplify-auth-context         # Code refactoring
style/mobile-job-card-spacing          # Visual/style changes
```

- Branch off `main` for all new work
- Keep branches short-lived; open a PR when ready
- Delete branches after merging

### Commit Messages

Follow **Conventional Commits**:

```
feat: add saved jobs count to navbar
fix: correct role guard on employer routes
docs: update README with localStorage keys
chore: upgrade react-router to v7.8
refactor: extract job card into reusable component
style: fix spacing on mobile job list
```

- Use present tense, lowercase, no period at the end
- Keep the subject line under 72 characters
- Add a body for non-obvious changes

### Pull Requests

- PR title should match the commit message format
- Include a summary and test plan in the PR description
- Target `main` as the base branch

## Coding Standards

### General

- **No TypeScript** — plain JSX throughout; do not add `.ts`/`.tsx` files
- **Functional components only** — no class components
- **Named exports** preferred over default exports for components. Note: existing components and pages still use `export default` (and `App.jsx` imports them that way) — use named exports for new components, but don't convert existing ones unless asked. Contexts already export `XProvider` + `useX` hook as named exports.
- Keep components focused — extract reusable pieces into `src/components/`

### Styling

- Use **Tailwind CSS utility classes** exclusively — no inline styles, no CSS modules
- Follow mobile-first responsive design (`sm:`, `md:`, `lg:` breakpoints)
- Dark mode via `ThemeContext` — use conditional class toggling, not `dark:` variants. Note: existing code does **not** follow this yet — almost every component/page uses `dark:` variants (enabled by `@variant dark (.dark &);` in `src/index.css`, with `ThemeContext` toggling the `dark` class on `<html>`); only `Register.jsx` uses the conditional pattern. Follow the rule in new code; don't mass-convert existing files unless asked.
- Brand colors are `primary-50`…`primary-950` (defined in the `@theme` block of `src/index.css`); prefer them over raw `blue-*`.

### State & Data

- Use React Context for shared state — no external state library
- Do not fetch data directly in page components; use services in `src/services/`. (Some existing pages — `PostJob`, `MyJobs`, `admin/CompanyManagement`, `admin/EmployerManagement` — read/write localStorage directly; don't copy that pattern.)
- All async service calls must use `delay()` to simulate latency (`delay(ms = 300)` from `src/utils/delay.js`)
- Persist user-specific data to localStorage using the established key pattern (`{entity}_{userId}`)

### Naming

- Components: `PascalCase` (e.g., `JobCard.jsx`)
- Variables/functions: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: match the default export name (e.g., `JobCard.jsx` exports `JobCard`)

### ESLint

Flat config (`eslint.config.js`). The `no-unused-vars` rule ignores variables starting with uppercase or underscore (`varsIgnorePattern: '^[A-Z_]'`). Run `npm run lint` before committing.

## Architecture

React 19 SPA using Vite 7, Tailwind CSS 4, and React Router 7. No TypeScript — plain JSX throughout.

### State Management

Two layers of React Context:

- **`src/context/`** — Core contexts: `AuthContext` (auth + dummy users + localStorage persistence), `JobContext` (applications, saved jobs, employer job CRUD), `ThemeContext`
- **`src/contexts/`** — Data-fetching contexts: `JobsDataContext` (cached job list with 5-min TTL), `CompaniesContext`

Provider nesting order (in App.jsx): AuthProvider → JobsDataProvider → JobProvider → CompaniesProvider → ThemeProvider

### Data Layer

Currently uses **mock data** with localStorage persistence — no real backend. Services in `src/services/` simulate async API calls using `delay()` from `src/utils/delay.js`. Seed data (`jobs`, `companiesData`) comes from `src/data/mockData.js`; users are **not** in mockData — they are `DUMMY_USERS` in `AuthContext.jsx`.

How the data flows:

- **Job list** = `mockData.jobs` + `globalPostedJobs` (merged in `companyService.fetchAllJobs`). `JobsDataContext` caches it (5-min TTL, refetches on window focus and on a 5-min interval). After changing jobs in localStorage, call `forceRefresh()` from `useJobsData()` or the UI won't update until the cache expires.
- **Employer posts a job** → `JobContext.postJob` writes both `postedJobs_{userId}` (employer's own list) and `globalPostedJobs` (public listing). Delete must remove it from both.
- **Job seeker applies / saves** → `JobContext` calls `jobApplicationService` / `savedJobService`, which key off the user read from `jobPortalUser` in localStorage (not from React state).
- **Applying requires a complete profile**: `user.profileComplete` is computed at login from `userProfile_{userId}` (needs jobTitle, location, experienceLevel, professionalBio, profilePictureName, resumeName); `applyForJob` returns `requiresProfile: true` otherwise. Employers/admins are always `profileComplete: true`.
- **Employer views applicants** → `jobApplicationService.getApplicationsByJob` scans every `jobApplications_*` key in localStorage (applicant names/emails are placeholders).
- Service-style responses from contexts are `{ success, error?, message? }` objects rather than thrown errors; services themselves throw.

localStorage keys:

| Key | Written by |
|---|---|
| `jobPortalUser`, `authToken` | `AuthContext` (session; token is a fake `mock-jwt-…`) |
| `registeredUsers` | `AuthContext.register`, `admin/EmployerManagement` |
| `userProfile_{userId}` | `profileService` (profile fields + resume/picture as data URLs) |
| `jobApplications_{userId}` | `jobApplicationService` |
| `savedJobIds_{userId}` | `savedJobService` |
| `postedJobs_{userId}`, `allApplications_{userId}` | `JobContext` (employer) |
| `globalPostedJobs` | `JobContext`, `PostJob`, `MyJobs` |
| `globalApplications` | `JobContext.getJobApplications` / `updateApplicationStatus` (legacy; nothing writes applications here — real ones live in `jobApplications_*`) |
| `contactMessages` | `contactService` |
| `companiesOverrides`, `deletedCompanyIds` | `admin/CompanyManagement` |
| `job-portal-theme` | `ThemeContext` |

Known inconsistencies (don't "fix" silently, but be aware):

- `JobContext`'s offline fallback reads `appliedJobs_{userId}` / `savedJobs_{userId}`, which nothing writes.
- `companiesOverrides` / `deletedCompanyIds` are written by the admin page but never read by `companyService`, so admin company edits don't affect public pages.
- Contexts and `JobsDataContext` log heavily with `console.log`.

### Routing & Roles

Three roles with route protection via `ProtectedRoute` component:

- **ROLE_JOB_SEEKER** — profile, applied-jobs, saved-jobs
- **ROLE_EMPLOYER** — post-job, employer/jobs, job-applicants/:jobId
- **ROLE_ADMIN** — admin/\*, admin pages in `src/pages/admin/`

Public routes: `/`, `/jobs`, `/jobs/:id`, `/companies`, `/companies/:id`, `/login`, `/register`, `/contact`. All routes are nested under `Layout` (Navbar + Footer + `<Outlet />`). `ProtectedRoute` (`allowedRoles` prop) redirects unauthenticated users to `/login` (passing `state.from`) and wrong-role users to `/`. A new protected page needs both a route in `App.jsx` and a link in `Navbar.jsx` for that role.

### Key Libraries

- Font Awesome + Lucide React for icons
- react-toastify for notifications

### CI

`.github/workflows/` contains Claude Code workflows (`claude.yml` for `@claude` mentions, `claude-code-review.yml` for PR review). They need an Anthropic credential configured as a repository secret to run.
