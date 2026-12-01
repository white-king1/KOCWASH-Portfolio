# KOCWASH – Full-Stack Laundry Management Platform

<div align="center">

### Simplifying Laundry Business Operations Through Technology

A digital laundry management ecosystem designed to help laundry business owners manage their daily operations, customers, staff, orders, pricing and subscriptions through web and mobile applications.

[![Live Website](https://img.shields.io/badge/Live_Website-KOCWASH-7D4196?style=for-the-badge)](https://www.kocwash.com)
[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![Flutter](https://img.shields.io/badge/Flutter-Mobile-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)

[![PHP](https://img.shields.io/badge/PHP-Backend-777BB4?style=flat-square&logo=php)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql)](https://www.mysql.com)
[![Blade](https://img.shields.io/badge/Laravel_Blade-Frontend-FF2D20?style=flat-square&logo=laravel)](https://laravel.com)
[![REST API](https://img.shields.io/badge/REST-API-009688?style=flat-square)](#api-development)

</div>

---

## 📌 Project Overview

**KOCWASH** is a laundry management platform built to simplify and improve how laundry businesses manage their daily operations.

The platform provides business owners with digital tools to manage laundry orders, customers, staff, service pricing, payments and subscriptions.

KOCWASH consists of a web application and a Flutter-powered mobile application, supported by a Laravel backend and REST API infrastructure.

The goal is to provide laundry businesses with a centralized solution for managing operations, improving efficiency and maintaining better control over their business activities.

**Live Website:** https://www.kocwash.com

---

## 👨‍💻 My Role & Contributions

I worked on the development of the KOCWASH web and mobile application ecosystem, covering frontend development, backend engineering, API development and mobile application integration.

My contributions include:

- Developing the backend using Laravel and PHP.
- Building the web application interface using Laravel Blade.
- Designing and implementing RESTful API endpoints.
- Implementing API authentication using Laravel Passport.
- Designing and managing relational database structures using MySQL.
- Developing the Flutter mobile application using Dart.
- Integrating the mobile application with the Laravel backend.
- Implementing business logic for orders, customers, staff and subscriptions.
- Developing application functionality for business operations and management.

---

## ✨ Key Features

### 1. Business Management
- Business dashboard and operational overview.
- Centralized management of laundry business activities.
- Business profile and account management.

### 2. Laundry Order Management
- Create and manage laundry orders.
- View order records and order details.
- Update order information and order status.
- Record order payments.
- Generate and manage order invoices.
- Manage order-related photos.

### 3. Customer Management
- Create and manage customer records.
- View customer information.
- Update customer details.
- Manage customer records associated with business operations.

### 4. Staff Management
- Create staff accounts.
- View and manage staff records.
- Update staff information.
- Manage staff access to business operations.

### 5. Pricing & Services
- Create laundry service prices.
- Manage available service types.
- View and manage pricing records.

### 6. Subscription Management
- View available subscription plans.
- Initiate subscription payments.
- View subscription payment history.
- Monitor subscription expiration periods.

### 7. Authentication & Account Management
- User registration and onboarding.
- OTP verification.
- Secure login and authentication.
- Password recovery and reset.
- User profile management.
- Password changes.
- Logout from individual or all devices.

### 8. Mobile Application
- Flutter-based mobile application.
- Backend API integration.
- Mobile access to supported business management functionality.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend Development | PHP, Laravel 12 |
| Web Frontend | Laravel Blade, HTML, CSS, JavaScript |
| Mobile Development | Flutter, Dart |
| Database | MySQL |
| API Architecture | RESTful APIs |
| API Authentication | Laravel Passport |
| Version Control | Git, GitHub |

---

## 🏗️ Application Architecture

KOCWASH uses a backend-driven architecture that supports both web and mobile application experiences.

```text
                  KOCWASH ECOSYSTEM
                         |
             +-----------+-----------+
             |                       |
       WEB APPLICATION        MOBILE APPLICATION
             |                       |
       Laravel Blade             Flutter / Dart
             |                       |
             +-----------+-----------+
                         |
                  LARAVEL BACKEND
                         |
                  REST API SERVICES
                         |
              LARAVEL PASSPORT AUTH
                         |
                    MYSQL DATABASE
```

The web application uses Laravel Blade for rendering its user interface, while the mobile application communicates with the Laravel backend through REST API endpoints.

---

## 📸 Application Screenshots

The following screenshots showcase selected interfaces from the KOCWASH web application.

> Replace the image paths below with the exact filenames of the screenshots uploaded into the `screenshots` folder.

### Business Dashboard
<img width="1354" height="631" alt="KOCWASH-MAIN-DASHBOARD-WEB" src="https://github.com/user-attachments/assets/b73dc51e-09a4-493f-855e-f68a6af5b4ca" />



### Order Management

<img width="1347" height="623" alt="KOCWASH-ORDER-MANAGEMENT-WEB" src="https://github.com/user-attachments/assets/62821d29-6862-47be-b7fb-566e14a0016b" />


### Customer Management

<img width="1352" height="633" alt="KOCWASH-CUSTOMER-MANAGEMENT-WEB" src="https://github.com/user-attachments/assets/39405bd8-cd8d-4cdc-970c-8a032c29a0ce" />


### Staff Management

<img width="1350" height="606" alt="KOCWASH-STAFF-MANAGEMENT-WEB" src="https://github.com/user-attachments/assets/35df874f-6639-40bf-8a18-ef890ac13dca" />

### Expenses Management

<img width="1355" height="634" alt="KOCWASH-EXPENSE-RECORD-MANAGEMENT-WEB" src="https://github.com/user-attachments/assets/ae789fd8-631b-4582-89f4-7dd6fb75e243" />


### Financial SummaryManagement

<img width="1352" height="640" alt="KOCWASH-FINANCIAL-SUMMARY-PAGE" src="https://github.com/user-attachments/assets/cf748120-2c3d-43fd-9f66-88634fc6e5d0" />


---

## 🔌 API Development

KOCWASH provides a Laravel REST API that supports communication between the backend services and the mobile application.

The API includes endpoints for:

- User registration and OTP verification.
- Authentication and access management.
- User profiles and account settings.
- Customer management.
- Staff management.
- Subscription plans and payment history.
- Service pricing management.
- Laundry order management.
- Order payments and invoices.
- Currency and location management.
- Bank account management.

### Authentication

API authentication is implemented using Laravel Passport, with Bearer Token authentication for protected endpoints.

Example request header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

The API is versioned under:

```text
/api/v1
```

Detailed API documentation is maintained separately from this public portfolio repository.

---

## 🌐 Live Application

**KOCWASH Web Application**

https://www.kocwash.com

**Mobile Application**

[View KOCWASH on Google Play](WILL SOON BE AVAILABLE)

---

## 🎯 Project Objectives

KOCWASH was developed to address operational challenges faced by laundry business owners by providing a centralized digital management platform.

The project demonstrates practical software engineering across:

- Full-stack web application development.
- Backend architecture and business logic.
- REST API development and authentication.
- Database design and management.
- Cross-platform mobile application development.
- Integration between web, mobile and backend systems.

---

## 👨‍💻 Developer

Developed by **[Your Professional Name](https://github.com/white-king1)**.

Full-Stack Web Developer | Laravel & PHP Developer | Flutter Developer | AI & DevOps Engineering Learner.

Interested in building scalable applications, developing reliable backend systems and continuously expanding my software engineering skills.

**GitHub:** https://github.com/white-king1

**Website:** https://www.kocwash.com

---

<div align="center">

### Building Practical Software Solutions Through Technology 🚀

**KOCWASH – Simplifying Laundry Business Management.**

</div>
