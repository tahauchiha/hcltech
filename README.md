# Healthcare Wellness & Preventive Care Portal

A full-stack web application focused on preventive care, secure health data handling, and patient–provider engagement.  
This project is based on the HCLTech hackathon problem statement and follows its expected architecture, scope, and MVP requirements.

---

## ✨ 1. Overview

This system provides:
- Patient & provider authentication  
- Patient wellness dashboard  
- Goal tracking (steps, sleep, water, etc.)  
- Preventive reminders  
- Provider dashboard with patient compliance view  
- Profile management  
- Public health information page  
- Basic CI/CD, deployment, logging, and secure handling of PHI

---

## 🏗️ 2. Tech Stack

### **Frontend**
- Next.js (React)
- TailwindCSS or CSS Modules
- REST API calls using fetch/axios

### **Backend**
- Node.js + Express.js
- MongoDB Atlas
- JWT authentication
- bcrypt password hashing
- Role-based authorization middleware

### **DevOps**
- GitHub Actions CI pipeline
- Vercel for frontend
- Render/Heroku/AWS/GCP for backend
- Environment secrets stored securely

---

## 📁 3. Repository Structure
health-wellness-portal/
│
├── frontend/ # Next.js app
│ ├── pages/
│ ├── components/
│ ├── styles/
│ └── package.json
│
├── backend/ # Express API
│ ├── src/
│ │ ├── models/
│ │ ├── routes/
│ │ ├── controllers/
│ │ ├── middleware/
│ │ └── server.js
│ └── package.json
│
├── .github/workflows/ci.yml
├── README.md
└── docs/

---

## 🔐 4. Environment Variables

### **Backend `.env`**
PORT=4000
MONGO_URI=<mongodb-atlas-uri>
JWT_ACCESS_SECRET=<secret>
JWT_REFRESH_SECRET=<secret>
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=7d

### **Frontend `.env.local`**
NEXT_PUBLIC_API_URL=http://localhost:4000/api

---

## 🚀 5. Running the Project

### **Backend**
cd backend
npm install
npm run dev
### **Frontend**
cd frontend
npm install
npm run dev
.github/workflows/ci.yml


