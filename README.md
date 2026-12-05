# 🍽️ Savoria — Multi-Restaurant Management Platform

### Restaurant Management • Full-Stack Development • IoT Integration

Savoria is a comprehensive multi-restaurant management platform designed to centralize and simplify restaurant operations through a unified web application.

Built with **React, TypeScript, Django, and Django REST Framework**, the platform provides dedicated interfaces for customers, chefs, managers, waiters, cashiers, delivery personnel, suppliers, and administrators.

It combines restaurant operations, order management, reservations, inventory, financial tracking, and IoT-based cold storage monitoring in one integrated system.




\


**Multi-Restaurant Management • Order Processing • Reservations • Inventory • Financial Tracking • IoT Monitoring**

---

## 📖 Project Overview

Savoria aims to provide a centralized solution for managing multiple restaurant establishments and their daily activities.

The platform combines a modern React frontend with a Django REST API backend to support different user roles and operational workflows.

Each user accesses a dedicated interface according to their role, allowing restaurant operations to be managed efficiently while maintaining centralized data and supervision.

## 🎯 Project Objectives

- Provide customers with a seamless experience for browsing menus, placing orders, and making reservations.
- Create dedicated workspaces for different restaurant professionals.
- Automate repetitive tasks such as notifications, revenue calculations, and table assignments.
- Simplify inventory management and ingredient procurement.
- Monitor cold storage conditions through temperature and humidity sensors.
- Centralize financial tracking and restaurant supervision.
- Improve communication between restaurant staff, suppliers, and customers.

## ✨ Main Features

### 👤 Customer Space

- JWT-based authentication.
- Browse restaurant menus and daily specials.
- Shopping cart management.
- Online order placement.
- Table reservations.
- Real-time order status tracking.
- Customer reviews and ratings.

### 🏢 Corporate Customer Space

- Professional order management.
- Corporate pricing.
- Business agreements and conventions.
- Corporate reports.

### 👨‍🍳 Chef Space

- Manage dishes and recipes.
- Manage ingredients.
- Monitor inventory.
- Prepare and manage daily menus.

### 📊 Manager Space

- Approve daily menus.
- Monitor restaurant revenue and expenses.
- Supervise employees.
- Manage orders and reservations.
- Monitor restaurant operations.

### 🍽️ Waiter Space

- Manage dine-in orders.
- Consult table reservations.
- Follow restaurant service operations.

### 💳 Cashier Space

- Monitor customer payments.
- Access financial reports.
- Track payment operations.

### 🚚 Delivery Space

- Track delivery orders.
- Update delivery statuses.
- Report unsuccessful deliveries.

### 📦 Supplier Space

- Review ingredient requirements.
- Validate supply requests.
- Monitor procurement operations.

### ⚙️ Administration

- Manage users and roles.
- Manage restaurants and dishes.
- Manage tables and reservations.
- Manage orders and reviews.
- Monitor financial indicators.
- Supervise the overall platform.

### 🌡️ IoT Monitoring

- Collect temperature and humidity measurements.
- Monitor cold storage conditions.
- Display visual alerts when abnormal measurements are detected.
- Support food safety monitoring.

## 🔄 Process Automation

Savoria integrates several automated workflows to reduce manual operations.

| Automation          | Description                                                          |
| ------------------- | -------------------------------------------------------------------- |
| Revenue Updates     | Automatically update restaurant revenue when a payment is recorded   |
| Staff Notifications | Notify relevant employees when new orders are created                |
| Profile Creation    | Automatically create a professional profile based on the user's role |
| Table Assignment    | Assign available tables according to requested capacity              |
| Menu Approval       | Implement a validation workflow involving managers and suppliers     |

## 🛠️ Technologies & Tools

### Frontend

| Technology      | Purpose                       |
| --------------- | ----------------------------- |
| React 19        | User interface development    |
| TypeScript      | Type-safe development         |
| Vite 5          | Development and build tooling |
| Tailwind CSS    | UI styling                    |
| shadcn/ui       | Reusable interface components |
| React Router 6  | Application navigation        |
| TanStack Query  | Server-state management       |
| Axios           | HTTP communication            |
| React Hook Form | Form management               |
| Zod             | Data validation               |
| Framer Motion   | Animations                    |
| Recharts        | Data visualization            |
| Lucide          | Icons                         |

### Backend

| Technology                 | Purpose                         |
| -------------------------- | ------------------------------- |
| Python                     | Backend programming language    |
| Django 5.2                 | Backend framework               |
| Django REST Framework 3.16 | REST API development            |
| SimpleJWT                  | JWT authentication              |
| Jazzmin                    | Django administration interface |
| Cloudinary                 | Image storage                   |
| WhiteNoise                 | Static file serving             |
| Gunicorn                   | Production application server   |
| SQLite                     | Development database            |
| PostgreSQL                 | Production database             |

### Deployment & Development Tools

- Render
- Cloudinary
- PyCharm
- Visual Studio Code
- Postman
- Git & GitHub

## 🏗️ System Architecture

Savoria follows a full-stack architecture:

```text
       Users & Restaurant Staff
                  |
                  v
       React 19 + TypeScript
                  |
                  v
             Axios API
                  |
                  v
       Django REST Framework
                  |
          +-------+-------+
          |               |
          v               v
      Database       Business Logic
          |               |
          v               v
    PostgreSQL       Automated Workflows
                          |
                 +--------+--------+
                 |        |        |
                 v        v        v
             Orders   Notifications  IoT
```

## 📁 Project Structure

```text
savoria-restaurant-management/
│
├── backend/
│   ├── savoria/              # Django configuration
│   ├── Account/              # Users, roles, notifications
│   ├── Restaurant/           # Restaurant operations
│   ├── templates/
│   ├── static/
│   ├── requirements.txt
│   └── manage.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── contexts/         # Authentication and carts
│   │   ├── layouts/          # Role-based layouts
│   │   ├── pages/
│   │   │   ├── chef/
│   │   │   ├── manager/
│   │   │   ├── server/
│   │   │   ├── cashier/
│   │   │   ├── delivery/
│   │   │   ├── supplier/
│   │   │   └── corporate/
│   │   └── services/
│   └── package.json
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git
- PostgreSQL (for production configuration)

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd savoria-restaurant-management
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend and backend will now be running locally.

> **Note:** Configure the required environment variables, database credentials, Cloudinary settings, and API URLs according to your project configuration before running the application.

## 📚 Skills Developed

Through this full-stack project, the following technical skills were explored:

- **Frontend Development:** Building modern interfaces with React and TypeScript.
- **Backend Development:** Developing REST APIs using Django REST Framework.
- **Authentication & Authorization:** Implementing JWT authentication and role-based access.
- **Database Management:** Working with SQLite and PostgreSQL.
- **API Integration:** Connecting frontend applications with backend services.
- **Workflow Automation:** Implementing automated notifications and business processes.
- **IoT Integration:** Monitoring environmental conditions using temperature and humidity measurements.
- **Data Visualization:** Presenting financial and operational information.
- **Deployment:** Working with Render and Cloudinary.
- **Collaborative Development:** Managing source code with Git and GitHub.

## 🏁 Conclusion

Savoria demonstrates how modern web technologies can be combined to develop a comprehensive restaurant management solution.

By integrating multiple user roles, automated workflows, inventory management, financial tracking, and IoT monitoring, the platform aims to simplify restaurant operations and improve coordination between different stakeholders.

The project provided valuable practical experience in full-stack development, REST API design, database management, authentication, process automation, and IoT integration.

---

### 🍽️ Savoria — Multi-Restaurant Management Platform

**React • TypeScript • Django • PostgreSQL • IoT**

*Full-Stack Development | Web Applications | Restaurant Management | Smart Systems*
