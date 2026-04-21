# Student Web Portal – WEB Engineering Lab (CYS-463)

A fully functional multi-page student portal built with **HTML5**, **CSS3**, **JavaScript**, and **Bootstrap 5**.  
This project was developed as part of the **Mid Semester LAB Sessional (Spring 2026)** for the course *WEB Engineering (CYS-463L)* at the Department of Computer Science.

> All requirements from the question paper are met, including form validation, dynamic dashboard, course selection, feedback system, and polished UI/UX.

---

## Features

### 1. Registration Page (`registration.html`)
- Student registration form with fields: Name, Email, Password, Confirm Password, Age, Gender
- **Bootstrap 5** styling
- **JavaScript validation**:
  - Presence check (no empty fields)
  - Email format validation
  - Password & Confirm Password match
  - Age must be numeric
- On successful validation → redirect to Dashboard (student name saved in `localStorage`)

### 2. Dashboard Page (`dashboard.html`)
- Displays welcome message using JavaScript
- Shows student name (retrieved from `localStorage`)
- Bootstrap **Navbar** and **Cards**
- Button to **Show Current Date & Time** (alert popup)
- Navigation links to: Courses, Feedback, Home

### 3. Course Selection Page (`courses.html`)
- List of courses using checkboxes:
  - Web Development
  - Artificial Intelligence
  - Database Systems
  - Mobile App Development
- **Submit Courses** button → displays selected courses in an alert
- Link back to Dashboard

### 4. Feedback Page (`feedback.html`)
- Form fields: Name, Comments, Rating (dropdown)
- Validation: presence check for all fields
- On successful submission → success message displayed (clears after 3 seconds)
- Link back to Dashboard

### 5. Home Page (`index.html`)
- Website title: **Student Portal**
- Bootstrap navigation bar with links to all pages
- CSS styling with hover effects and UI enhancements (glassmorphism, gradient buttons, animated background)

---

## 🛠️ Technologies Used

- **HTML5** – structure
- **CSS3** – custom styling, animations, glassmorphism
- **Bootstrap 5** – responsive layout, navbar, cards, forms
- **JavaScript (ES6)** – validation, local storage, date/time, dynamic content
- **Font Awesome 6** – icons
- **Google Fonts** – Plus Jakarta Sans

---

##  File Structure
student-portal/
├── index.html # Homepage with navigation & feature cards
├── registration.html # Registration form with JS validation
├── dashboard.html # Welcome message + date/time button + cards
├── courses.html # Course checkboxes + alert on submit
├── feedback.html # Feedback form with validation + success message
└── README.md # Project documentation
How to Run Locally
1. **Clone or download** this repository:
   ```bash
   git clone https:///Mueez Razzaq/student-web-portal.git
