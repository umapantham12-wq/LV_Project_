# LV_Project_
Authentication Backend System using Node.js, Express, and MongoDB with JWT-based user login and registration APIs.
# Authentication Backend System

This project is a backend authentication system built using Node.js, Express, and MongoDB.

## 🚀 Features
- User Registration API
- User Login API
- Password handling using hashing
- JWT token-based authentication
- MongoDB database integration

## 🛠️ Tech Stack
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)

## 📌 API Endpoints

### Register User
POST /api/auth/register

Request Body:
{
  "name": "Uma",
  "email": "uma@gmail.com",
  "password": "123456"
}

### Login User
POST /api/auth/login

Request Body:
{
  "email": "uma@gmail.com",
  "password": "123456"
}

## 🧪 Testing
All APIs were tested using Thunder Client.

## ✅ Status
Project completed and working successfully.
