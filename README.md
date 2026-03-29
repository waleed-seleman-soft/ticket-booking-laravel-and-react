# Train Booking System (Full Stack Project)

A full-stack web application for booking train tickets, built with React (Frontend) and Laravel (Backend API).  
This project demonstrates real-world features like authentication, booking management, admin dashboards, and RESTful API integration.

---

## Screenshots

### Home Page
![Home Page 1](./screenshots/home%20page%201.png)
![Home Page 2](./screenshots/home%20page%202.png)

### Authentication
![Login](./screenshots/login.png)

### Search Results
![Search Schedules](./screenshots/search%20schedules.png)

### Booking Process
![Booking Step 1](./screenshots/booking%201.png)
![Booking Step 2](./screenshots/booking%202.png)
![Booking Step 3](./screenshots/booking%203.png)

### Payment
![Payment](./screenshots/payment.png)

### User Dashboard
![My Bookings](./screenshots/my%20bookings.png)

### Admin Dashboard
![Admin 1](./screenshots/admin%201.png)
![Admin 2](./screenshots/admin%202.png)

---

## Features

### User Features
- User registration and login (Laravel Breeze and Google Auth)
- Search trains between stations
- View train schedules and seat availability
- Book train tickets
- View booking history
- Cancel bookings
- Download ticket (PDF)
- User profile management

### Admin Features
- Manage trains, stations, and routes
- Manage schedules and seat capacity
- View and manage all bookings
- Manage users

### Additional Features
- Email verification
- Real-time seat availability
- QR code ticket verification
- Payment integration (Stripe)
- Admin analytics dashboard
- Pagination and filtering

---

## System Architecture
React Frontend -> Laravel REST API -> MySQL Database

---

## Tech Stack

### Frontend
- React.js
- React Router
- Axios
- Tailwind CSS
- React Query

### Backend
- Laravel
- Laravel Sanctum (Authentication)
- Breeze Auth
- Google Auth

### Database
- MySQL

---

## Project Structure

### Frontend (React)
src/: 
─ pages/
─ components/
─ services/
─ context/
─ hooks/


### Backend (Laravel)

app/:
─ Models/
─ Http/Controllers/
─ Http/Requests/
─ Services/

---

## Database Schema

### Main Tables
- users
- stations
- trains
- routes
- schedules
- bookings
- passengers

---

## Booking Flow

1. User searches for trains  
2. Selects a train and schedule  
3. Chooses seats  
4. Confirms booking  
5. Payment with Stripe 
6. Ticket is generated (PDF and QR)
