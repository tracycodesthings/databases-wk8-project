# ☕ Cafe Management System (MySQL)

## 📌 Overview
This project implements a **relational database** for managing a cafe.  
It supports tracking customers, menu items, orders, and payments, while demonstrating **One-to-One, One-to-Many, and Many-to-Many relationships** in MySQL.

---

## 🗄️ Database Schema

### Entities
1. **Customers** – Stores customer details.  
2. **MenuItems** – Represents food and drinks available at the cafe.  
3. **Orders** – Tracks customer orders.  
4. **OrderItems** – Junction table mapping menu items to orders (Many-to-Many).  
5. **Payments** – Records payments for each order (One-to-One).  

### Relationships
- **One-to-Many** → A customer can place multiple orders.  
- **Many-to-Many** → An order can contain multiple menu items, and each menu item can appear in many orders.  
- **One-to-One** → Each order has one payment.  

---

## ⚙️ Setup Instructions

1. **Create the database**
   ```sql
   CREATE DATABASE CafeDB;
   USE CafeDB;
