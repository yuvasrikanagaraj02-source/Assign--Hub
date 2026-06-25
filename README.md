# AssignHub — Academic Assignment Management System

Full-stack web app: HTML/CSS/JS frontend + Node.js/Express backend + **MongoDB Atlas**.

---

## Project Structure

```
assignhub/
├── backend/
│   ├── config/
│   │   └── db.js                # MongoDB Atlas connection (Mongoose)
│   ├── middleware/
│   │   ├── auth.js              # JWT authentication + role guards
│   │   ├── upload.js            # Multer file upload config
│   │   └── errorHandler.js      # Global error handler
│   ├── models/
│   │   ├── User.js              # User schema (student / admin)
│   │   ├── Assignment.js        # Assignment schema
│   │   ├── Submission.js        # Submission schema
│   │   ├── Notification.js      # Notification schema
│   │   └── PasswordResetToken.js# OTP reset token schema
│   ├── routes/
│   │   ├── auth.js              # /api/auth/*
│   │   ├── assignments.js       # /api/assignments/*
│   │   ├── submissions.js       # /api/submissions/*
│   │   ├── users.js             # /api/users/*
│   │   ├── notifications.js     # /api/notifications/*
│   │   └── analytics.js         # /api/analytics/*
│   ├── uploads/
│   │   ├── assignments/         # Assignment files uploaded by admin
│   │   └── submissions/         # Student submission files
│   ├── server.js                # Express app entry point
│   ├── seed.js                  # Seeds admin account into MongoDB
│   ├── package.json
│   └── .env                     # ← YOU MUST EDIT THIS
└── frontend/
    ├── api.js                   # Shared API client (injected into all pages)
    ├── login.html
    ├── register.html
    ├── forgot-password.html
    ├── verify-email.html
    ├── admin-dashboard.html
    ├── admin-assignments.html
    ├── admin-submissions.html
    ├── admin-students.html
    ├── admin-registrations.html
    ├── admin-notifications.html
    ├── admin-analytics.html
    ├── admin-settings.html
    ├── student-dashboard.html
    ├── student-assignments.html
    ├── student-submissions.html
    ├── student-notifications.html
    └── student-settings.html
```

---

## Prerequisites

- **Node.js** v18+ (`node -v`)
- **MongoDB Atlas** account — [cloud.mongodb.com](https://cloud.mongodb.com) (free tier works)

> PostgreSQL is no longer required. The database is fully hosted on MongoDB Atlas and works from any location after deployment.

---

## Step 1 — Set Up MongoDB Atlas

1. Go to [cloud.mongodb.com](https://cloud.mongodb.com) and sign in / create a free account.
2. Create a new **Project** and a free **M0 Cluster**.
3. Under **Database Access** → Add a database user with a username and password.
4. Under **Network Access** → Click **Add IP Address** → select **Allow Access from Anywhere** (`0.0.0.0/0`).
5. Click **Connect** on your cluster → **Drivers** → copy the connection string. It looks like:
   ```
   mongodb+srv://youruser:yourpassword@cluster0.xxxxx.mongodb.net/
   ```

---

## Step 2 — Configure Environment

Edit `backend/.env`:

```env
PORT=5000
NODE_ENV=development

# Paste your MongoDB Atlas connection string here:
MONGODB_URI=mongodb+srv://youruser:yourpassword@cluster0.xxxxx.mongodb.net/
MONGODB_DB_NAME=assignhub

JWT_SECRET=replace_with_64_random_chars
JWT_EXPIRES_IN=7d

ADMIN_EMAIL=admin@assignhub.edu
ADMIN_PASSWORD=Admin@123

FRONTEND_URL=http://localhost:5000
UPLOAD_PATH=./uploads
MAX_FILE_SIZE=10485760
```

Only `MONGODB_URI` needs to be pasted from Atlas. Everything else can stay as-is for local development.

---

## Step 3 — Install Dependencies

```bash
cd backend
npm install
```

---

## Step 4 — Seed Admin Account

```bash
node seed.js
```

This creates the admin account in MongoDB:
- **Email:** `admin@assignhub.edu`
- **Password:** `Admin@123`

> Run this only once. If run again it will safely skip if admin already exists.

---

## Step 5 — Run the Application

```bash
npm start
```

Open **http://localhost:5000** in your browser.

---

## Login Credentials

| Role    | Email / Roll No              | Password     |
|---------|------------------------------|--------------|
| Admin   | admin@assignhub.edu          | Admin@123    |
| Student | *(register via the app)*     | *(your own)* |

Students register through the app and must be approved by the admin before they can log in. Students can log in with their **email or roll number**.

---

## API Endpoints

### Auth
| Method | Endpoint                      | Description              | Auth     |
|--------|-------------------------------|--------------------------|----------|
| POST   | /api/auth/register            | Student registration     | Public   |
| POST   | /api/auth/login               | Login (student or admin) | Public   |
| GET    | /api/auth/me                  | Get current user         | Required |
| POST   | /api/auth/forgot-password     | Request reset OTP        | Public   |
| POST   | /api/auth/verify-reset-token  | Verify OTP               | Public   |
| POST   | /api/auth/reset-password      | Set new password         | Public   |
| PUT    | /api/auth/profile             | Update profile           | Required |
| PUT    | /api/auth/change-password     | Change password          | Required |

### Assignments
| Method | Endpoint                        | Description              | Auth    |
|--------|---------------------------------|--------------------------|---------|
| GET    | /api/assignments                | List assignments         | Any     |
| GET    | /api/assignments/:id            | Get assignment           | Any     |
| POST   | /api/assignments                | Create (with file)       | Admin   |
| PUT    | /api/assignments/:id            | Update                   | Admin   |
| DELETE | /api/assignments/:id            | Delete                   | Admin   |
| GET    | /api/assignments/:id/download   | Download file            | Any     |

### Submissions
| Method | Endpoint                         | Description              | Auth    |
|--------|----------------------------------|--------------------------|---------|
| GET    | /api/submissions                 | List submissions         | Any     |
| GET    | /api/submissions/:id             | Get submission           | Any     |
| POST   | /api/submissions                 | Submit assignment        | Student |
| PUT    | /api/submissions/:id/grade       | Grade submission         | Admin   |
| GET    | /api/submissions/:id/download    | Download file            | Any     |

### Users
| Method | Endpoint                              | Description                  | Auth    |
|--------|---------------------------------------|------------------------------|---------|
| GET    | /api/users                            | List all users               | Admin   |
| POST   | /api/users                            | Add student directly         | Admin   |
| GET    | /api/users/stats                      | Admin dashboard stats        | Admin   |
| GET    | /api/users/student-stats              | Student's own stats          | Student |
| GET    | /api/users/pending-registrations      | List pending registrations   | Admin   |
| GET    | /api/users/me                         | Get own profile              | Any     |
| PUT    | /api/users/me                         | Update own profile           | Any     |
| PUT    | /api/users/me/avatar                  | Update avatar                | Any     |
| GET    | /api/users/:id                        | Get user by ID               | Admin   |
| PATCH  | /api/users/:id/status                 | Approve / suspend student    | Admin   |
| DELETE | /api/users/:id                        | Remove student               | Admin   |

### Notifications
| Method | Endpoint                              | Auth    |
|--------|---------------------------------------|---------|
| GET    | /api/notifications                    | Any     |
| GET    | /api/notifications/unread-count       | Any     |
| PATCH  | /api/notifications/:id/read           | Any     |
| PATCH  | /api/notifications/mark-all-read      | Any     |
| DELETE | /api/notifications/:id                | Any     |
| POST   | /api/notifications/broadcast          | Admin   |

### Analytics
| Method | Endpoint                          | Auth  |
|--------|-----------------------------------|-------|
| GET    | /api/analytics/overview           | Admin |
| GET    | /api/analytics/assignment/:id     | Admin |

---

## Features

### Students
- Register → wait for admin approval
- Login with email or roll number
- View active / upcoming assignments
- Submit files (PDF, Word, Excel, PowerPoint, zip, images — max 10MB)
- Track submission status and grades
- View notifications (grade alerts, deadlines)
- Update profile, avatar, and password

### Admins
- Predefined admin account (created via `node seed.js`)
- Approve / reject student registrations
- Create assignments with file attachments
- View all submissions per assignment
- Grade submissions with score + feedback
- Broadcast notifications to all students
- Analytics dashboard (completion rate, scores, trends, department breakdown)
- Manage students (approve, suspend, remove)

### Security
- JWT tokens (7-day expiry)
- bcrypt password hashing (10 rounds)
- Role-based route guards (admin / student)
- Helmet security headers
- File type + size validation on upload
- MongoDB injection-safe (Mongoose ODM with typed schemas)
- CORS configured

---

## Why MongoDB Atlas Instead of PostgreSQL?

The original PostgreSQL setup worked locally but broke after deployment because most free hosting platforms (Render, Railway free tier, etc.) do not support persistent PostgreSQL connections or require paid add-ons. MongoDB Atlas provides a **free, cloud-hosted database** that is accessible from any server or location without any extra configuration — just paste the connection string and it works.

---

## Troubleshooting

**"MongoDB connection error"**
→ Check `MONGODB_URI` in `.env`. Make sure your Atlas cluster is running and Network Access allows `0.0.0.0/0`.

**"EADDRINUSE: port 5000"**
→ Change `PORT` in `.env` or kill the process using port 5000.

**Student login shows "awaiting approval"**
→ Log in as admin → Admin Registrations → Approve the student.

**File upload fails**
→ The `uploads/` directory is auto-created on first run. Check that `UPLOAD_PATH` in `.env` is writable. Max size is 10MB by default.

**Reset password OTP not received**
→ In development mode, the OTP is returned in the API response as `dev_token`. Check browser DevTools → Network → forgot-password response.

**Admin account missing after fresh deploy**
→ Run `node seed.js` once from the `backend/` directory to re-create it.
