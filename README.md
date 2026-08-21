<div align="center">

# 🎯 JobTrack

### Where job hunting stops feeling like a full-time job.

**A full-stack job portal built for three kinds of people — the ones looking for work, the ones hiring, and the ones keeping the platform honest.**

[![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=black)](#)
[![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=node.js&logoColor=white)](#)
[![Express](https://img.shields.io/badge/Server-Express-000000?logo=express&logoColor=white)](#)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb&logoColor=white)](#)
[![JWT](https://img.shields.io/badge/Auth-JWT-black?logo=jsonwebtokens)](#)

</div>

---

## 🧩 Why I built this

Most job portal clones stop at "post a job, apply to a job." That's not how hiring actually works.

Real hiring has **three sides pulling in different directions** — a seeker trying to stand out, a recruiter trying to filter noise, and an admin trying to keep the whole thing from turning into spam. JobTrack is built around that tension, not around it away.

---

## 👥 Three roles, three different apps in one

<table>
<tr>
<td width="33%" valign="top">

### 🔍 Job Seeker
Find the right job, not just *a* job.

- Advanced filters — location, salary, experience, skills
- Apply and track status via **Kanban board or table view**
- Bookmark jobs for later
- Personal dashboard with application analytics

</td>
<td width="33%" valign="top">

### 🏢 Recruiter
Hire faster, filter smarter.

- Post, edit, delete listings
- Search candidates by skill / location / experience
- Manage applicants and update status
- Dashboard with hiring funnel & trends

</td>
<td width="33%" valign="top">

### 🛡️ Admin
Keep the platform clean.

- Activate / deactivate users
- Manage companies & listings
- Remove bad postings
- Platform-wide stats

</td>
</tr>
</table>

---

## ⚙️ Tech Stack

| Layer | Stack |
|---|---|
| **Frontend** | React.js · React Router · Axios · Context API · Recharts |
| **Backend** | Node.js · Express.js · JWT · bcrypt |
| **Database** | MongoDB · Mongoose |

---

## 🏗️ How it's wired together

```
Register → Login → JWT issued → Protected routes (role-checked)
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
              Job Seeker           Recruiter              Admin
           (search, apply,      (post jobs, review     (moderate users,
            track status)         applicants)             companies, jobs)
```

**Application pipeline:**
`Applied → Under Review → Shortlisted → Interview → Selected / Rejected`

Every status change is role-guarded at the middleware level — a seeker can't shortlist themselves, and a recruiter can't touch another company's listings.

---

## 🚀 Getting Started

### You'll need
- Node.js 18+
- MongoDB (local or Atlas)

### Backend
```bash
cd jobtrack/backend
npm install
cp .env.example .env
npm run seed     # loads demo data
npm run dev       # → http://localhost:5000
```

### Frontend
```bash
cd jobtrack/frontend
npm install
npm run dev       # → http://localhost:3000
```

### Try it instantly

| Role | Email | Password |
|---|---|---|
| Job Seeker | `seeker@jobtrack.com` | `seeker123` |
| Recruiter | `recruiter@jobtrack.com` | `recruiter123` |
| Admin | `admin@jobtrack.com` | `admin123` |

---

## 📡 API Reference

<details>
<summary><strong>Auth</strong></summary>

```
POST   /api/auth/register     Register a new user
POST   /api/auth/login        Login → returns JWT
GET    /api/auth/me           Get current user (protected)
```
</details>

<details>
<summary><strong>Jobs</strong></summary>

```
GET    /api/jobs?search=&location=&salaryMin=&salaryMax=&experienceMin=&experienceMax=&jobType=
POST   /api/jobs               Post a job (recruiter)
PUT    /api/jobs/:id           Edit a job (recruiter)
DELETE /api/jobs/:id           Delete a job (recruiter)
```
</details>

<details>
<summary><strong>Applications</strong></summary>

```
POST   /api/applications              Apply for a job (seeker)
GET    /api/applications/my           My applications (seeker)
PUT    /api/applications/:id/status   Update status (recruiter)
```
</details>

<details>
<summary><strong>Dashboards</strong></summary>

```
GET    /api/dashboard/seeker      Job seeker stats
GET    /api/dashboard/recruiter   Recruiter stats
GET    /api/admin/stats           Admin platform stats
```
</details>

---

## 🎓 What this project demonstrates

- **JWT authentication** with a full register → login → protected route flow
- **Role-based authorization** enforced via middleware, not just UI hiding
- **Complex MongoDB queries** — multi-field filtering across text, range, and category
- **Stateful workflows** — a real application status pipeline, not a boolean flag
- **Data visualization** — role-specific dashboards using Recharts

---

<div align="center">

Built as a hands-on deep dive into full-stack architecture and role-based systems design.

</div>
