# Lead Management Project

This project is a simple full-stack **Lead Management application** built using **React (frontend)** and **Express + MongoDB (backend)**.  
It allows you to capture potential customer leads, track them, update their status, and remove them if needed.

---

## Features

- **Add Leads:** Capture name, email, phone number, and feedback.
- **View Leads:** See all captured leads in a table or card view (mobile responsive).
- **Update Status:** Mark leads as "Contacted" to track follow-ups.
- **Delete Leads:** Remove leads from the system if needed.
- **Pagination:** Navigate through leads when there are many entries.
- **Responsive Design:** Built with Tailwind CSS for a clean look on any device.

---

## Project Structure

lead-task-full-stack/
├── frontend/ # React + Tailwind frontend
├── backend/ # Express.js backend with routes, controllers, and DB connection
├── .gitignore # Ignored files like node_modules and .env
└── README.md # This file


---

## Setup Instructions

### Backend

1. Open terminal and go to backend folder:
   ```bash
   cd backend

Install dependencies:

npm install


Create a .env file in the backend folder:

PORT=8000
MONGODB=<your-mongodb-connection-string>

tart the server:

node app.js


The backend API will run at: http://localhost:8000/api/v1/lead

Frontend

Go to the frontend folder:

cd frontend


Install dependencies:

npm install


Create a .env file in the frontend folder:

VITE_BACKEND_URL=http://localhost:8000


Start the frontend:

npm run dev

Open the URL shown in the terminal (default is usually http://localhost:5173) to access the app.