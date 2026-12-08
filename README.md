# JustiFi Backend

Backend of **JustiFi**, a web-based Online Dispute Resolution (ODR) and legal service platform. It provides secure REST APIs for arbitration, mediation, lawyer booking, payments, and case management across five user roles.

> This repository contains the **backend only**. The React frontend was developed separately by teammates.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [System Design](#system-design)
- [Features](#features)
- [Security](#security)
- [File Management](#file-management)
- [Payment Integration](#payment-integration)
- [Database Design and Performance](#database-design-and-performance)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Author](#author)

## Overview

JustiFi helps users resolve disputes digitally through mediation and arbitration, and hire lawyers without going through lengthy traditional procedures. This backend handles authentication, role-based access, case management, appointment booking, payments, secure document storage, and admin analytics.

**User roles:** User, Lawyer, Mediator, Arbitrator, Admin.

## Tech Stack

| Area | Technology |
|---|---|
| Runtime / Framework | Node.js, Express.js |
| Database | MongoDB with Mongoose |
| Authentication | Firebase Authentication, JWT |
| File storage | Firebase Storage, AES-256 encrypted local storage |
| Payment | SSLCommerz |
| Testing | Postman, Jest, Supertest |

## Architecture

The backend follows a three-tier design and REST principles:

```
Frontend (React)  -->  Express.js REST API  -->  MongoDB
                            |
                            +--> Firebase (Auth, Storage)
                            +--> SSLCommerz (Payments)
                            +--> Encrypted local file storage
```

Code is organized by feature: each module has its own route file, and shared logic such as token verification lives in `middleware/`.

## System Design

### Flow Chart

End-to-end arbitration flow: case filing, admin review, arbitrator assignment, defendant response, payment, hearing, and final verdict.

![Flow chart of JustiFi](image/flowchart.png)

### Context Diagram

The backend and the external actors it interacts with: User, Admin, Lawyer / Mediator / Arbitrator, and the Payment Gateway.

![Context diagram of JustiFi](image/context-diagram.png)

### Data Flow Diagram (Level 1)

Main processes, the data stores they use, and how data moves between them.

![Data flow diagram of JustiFi](image/dfd.png)

## Features

**Authentication and Users**
- Registration and login with Firebase Authentication
- JWT generation and verification for protected routes, logout handling
- User management: create user, duplicate email handling, profile fetch and update

**Role-Based Access Control**
- Five roles: User, Lawyer, Mediator, Arbitrator, Admin
- Middleware that validates the token and restricts each route by role
- Unauthorized access returns the correct HTTP status (401 / 403)

**Lawyer, Mediator and Arbitrator Management**
- Profile creation and updates
- Admin access to fetch and manage professionals
- Certificates uploaded and stored through Firebase Storage

**Booking and Appointments**
- Lawyers set their available time slots
- Users create bookings and update booking status
- Validation of booking input

**Case Management**
- Create, track, and manage cases with status updates
- Mediation: payment-based request creation with access restrictions
- Arbitration: access control, role validation, and ID validation
- Automated, neutral lawyer / arbitrator assignment

**Payments**
- SSLCommerz integration with success, fail, and pending states
- Transaction verification and logging

**Blog**
- Create and fetch legal awareness blog posts

**Admin Dashboard**
- User management and system oversight
- Aggregated statistics: total, completed, and pending cases, and payment summaries

## Security

- **Authentication:** Firebase Authentication plus JWT for protected API access
- **Authorization:** role-based access control on every protected route
- **File validation:** file type and file size checks on every upload
- **Restricted access:** sensitive legal documents can only be accessed by authorized users
- **Encryption:** AES-256 encryption for sensitive legal documents (see below)
- **Error handling:** consistent responses for 400, 401, 403, 404, and 500 cases

## File Management

Files are handled by sensitivity:

| File type | Storage |
|---|---|
| Profile images (User, Lawyer, Mediator) | Firebase Storage |
| Certificates (Lawyer / professional) | Firebase Storage |
| General documents | Firebase Storage |
| Sensitive legal documents (verdicts, land-related documents, etc.) | AES-256 encrypted, stored on the local server |

- For Firebase Storage files, the file URL or storage path is saved in MongoDB.
- Sensitive documents are encrypted with AES-256 before being written to disk. Without the correct key the file is unreadable.
- Access to files requires authentication and authorization.

## Payment Integration

Payments use **SSLCommerz**, a third-party gateway that supports multiple payment methods (for example bKash, Nagad, and cards), so users can pay with the method they prefer.

Flow:
1. The user starts a payment for a booking or a mediation request.
2. The backend creates a payment session with SSLCommerz and redirects the user to the gateway.
3. SSLCommerz calls back the backend with a **success**, **fail**, or **pending** result.
4. The backend verifies the transaction and logs it.
5. The related booking or case is updated based on the verified result.

> Tested in SSLCommerz **sandbox** mode. Real-world redirect behavior requires production credentials.

## Database Design and Performance

MongoDB with Mongoose is used for flexible case and document data. Query performance techniques used:

| Technique | Where it is used |
|---|---|
| **Indexing** | Frequently searched fields: `userId`, lawyer specialization, case status, appointment dates |
| **Compound index** | `userId` + `status` for faster case retrieval |
| **Pagination** | `skip()` and `limit()` to load data in small batches |
| **Selective fields** | `select()` to fetch only required fields |
| **Lean queries** | `lean()` for read-only queries to reduce Mongoose overhead |
| **Aggregation pipeline** | Admin dashboard statistics: total, completed, pending cases, and payment summaries |
| **Populate** | Related data such as lawyer details for a case, selecting only necessary fields |
| **Query analysis** | `explain("executionStats")` to check documents examined and index usage |

## Testing

**API testing (Postman)** covers all major modules: authentication, users, lawyers, booking and appointments, payments, mediation, arbitration, blog, and role-based access control. Each endpoint was checked for correct status codes, response structure, authentication and authorization, and database consistency.

Test categories: functional, authentication (JWT), authorization (RBAC), validation (missing fields, invalid IDs), error handling (400 / 401 / 403 / 404 / 500), payment flow (sandbox), and edge cases (empty results, duplicate records).

**Unit testing (Jest + Supertest)** covers the authentication route, JWT middleware, protected route access, root route, and 404 handling, using `NODE_ENV=test`.

To run the automated tests:

```bash
npm test
```

## Getting Started

### Prerequisites

- Node.js (LTS)
- MongoDB (local or Atlas)
- A Firebase project (Authentication and Storage enabled)
- An SSLCommerz sandbox account

### Installation

```bash
git clone <your-repo-url>
cd <your-repo-folder>
npm install
```

Create a `.env` file (see below), then start the server:

```bash
npm start
```



## Project Structure

```
.
├── config/
│   └── db.js                      # MongoDB connection
├── middleware/
│   ├── verifyToken.js             # JWT verification for protected routes
│   └── verifyAdmin.js             # Restricts routes to admin users
├── routes/
│   ├── auth.routes.js             # Authentication
│   ├── user.routes.js             # User management
│   ├── lawyer.route.js            # Lawyer profiles and management
│   ├── bookedLawyer.routes.js     # Lawyer booking and appointments
│   ├── mediator.routes.js         # Mediator management
│   ├── mediation.routes.js        # Mediation cases
│   ├── arbitrator.routes.js       # Arbitrator management
│   ├── arbitration.routes.js      # Arbitration cases
│   └── blog.routes.js             # Blog posts
├── index.js                       # Server entry point
├── package.json
└── .gitignore
```

### Route modules

| File | Responsibility |
|---|---|
| `auth.routes.js` | Authentication and JWT |
| `user.routes.js` | Create user, duplicate email handling, profile fetch |
| `lawyer.route.js` | Lawyer profile update, admin fetch, authorization checks |
| `bookedLawyer.routes.js` | Create booking, update booking status, payment-linked booking |
| `mediator.routes.js` / `mediation.routes.js` | Mediators and payment-based mediation requests |
| `arbitrator.routes.js` / `arbitration.routes.js` | Arbitrators and arbitration cases with role validation |
| `blog.routes.js` | Create and fetch blogs |

## Author

**Md Mehedi Hasan** - Backend and Security Developer

Final Year Design Project, Department of Computer Science and Engineering, United International University.
