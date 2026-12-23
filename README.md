# 🏡 Vyha Stays – Homestay Booking Platform

Vyha Stays is a full-stack homestay booking platform designed to connect travellers with comfortable accommodation options. It allows users to explore homestays, manage property listings, make bookings, submit reviews, and access customer support.

Built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**.

## 🚀 Features

### 🔐 User Authentication
- User registration and login.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Tourist, Host, and Admin user roles.

### 🏠 Homestay Management
- Browse available homestays.
- View detailed property information.
- Create and manage homestay listings.
- Host property management.

### 📅 Booking Management
- Create accommodation bookings.
- View booking history.
- Cancel bookings.
- Manage check-in and check-out information.

### ⭐ Reviews and Ratings
- Submit property reviews.
- Add ratings and comments.
- View reviews for individual homestays.

### 🎧 Customer Support
- Submit support requests.
- Associate requests with bookings.
- Track support request status.

### 💻 Responsive Frontend
- Interactive React-based user interface.
- User-friendly navigation.
- Responsive layouts for different screen sizes.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| HTML5 | Webpage structure |
| CSS3 | Styling |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modelling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Git & GitHub | Version control |

## 🏗️ Project Architecture

Vyha Stays follows a client-server architecture.

- **Frontend:** Handles user interactions, navigation, and presentation.
- **Backend:** Handles authentication, application logic, and REST APIs.
- **Database:** Stores user, homestay, booking, review, and support information.

## 📂 Project Structure

```text
Vyha-Stays/
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
│
├── Backend/
│   ├── config/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── homestayController.js
│   │   ├── bookingController.js
│   │   ├── reviewController.js
│   │   └── supportController.js
│   │
│   ├── data/
│   ├── middleware/
│   ├── models/
│   │   ├── User.js
│   │   ├── Homestay.js
│   │   ├── Booking.js
│   │   ├── Review.js
│   │   └── SupportRequest.js
│   │
│   ├── routes/
│   ├── seed.js
│   ├── server.js
│   └── package.json
│
└── README.md
```

*Note: The frontend structure above is a suggested layout. Adjust it to match your actual frontend files.*

## 🔗 API Endpoints

Base URL: `http://localhost:8000`

### Authentication – `/api/auth`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | User login |
| GET | `/api/auth/profile` | Get user profile |

### Homestays – `/api/homestays`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/homestays` | Create homestay |
| GET | `/api/homestays` | Get all homestays |
| GET | `/api/homestays/:id` | Get homestay details |
| GET | `/api/homestays/host/my-stays` | Get host properties |
| DELETE | `/api/homestays/:id` | Delete homestay |

### Bookings – `/api/bookings`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/bookings` | Create booking |
| GET | `/api/bookings/my` | Get personal bookings |
| DELETE | `/api/bookings/:id` | Cancel booking |

### Reviews – `/api/reviews`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/reviews` | Submit review |
| GET | `/api/reviews/:id` | Get homestay reviews |

### Support – `/api/support`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/support` | Create support request |
| GET | `/api/support/myrequests` | Get personal requests |
| PUT | `/api/support/:id` | Update request status |

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Vyha-Stays
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the Backend directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start the backend:

```bash
npm start
```

Backend URL:

```text
http://localhost:8000
```

### 3. Frontend Setup

Open a new terminal:

```bash
cd Frontend
npm install
npm run dev
```

Open the local development URL displayed in the terminal.

## 🎯 Project Objectives

- Simplify the process of finding and booking homestays.
- Provide property management facilities for hosts.
- Implement authentication and RESTful APIs.
- Develop a responsive and user-friendly web application.
- Gain practical experience in full-stack development.

## 🔮 Future Enhancements

- Online payment gateway integration.
- Advanced search and filtering.
- Email notifications.
- Interactive maps and location-based recommendations.
- Enhanced authorization and resource ownership validation.
- Automated testing and API documentation.

## 👩‍💻 Developer

**Yamuna Yaparla**

Computer Science and Engineering Student

GitHub: [yamuna-yaparla](https://github.com/yamuna-yaparla)

---

⭐ If you find this project interesting, feel free to explore the repository!
