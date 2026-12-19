# BiteBuddy

A full-stack college canteen food ordering web application built with the MERN stack for Government College of Engineering Kannur, allowing students and faculty to browse menus, search food items, place orders, and share reviews.

## Project Overview

BiteBuddy streamlines campus dining by replacing manual queues with a clean web interface tailored for GCE Kannur. It features fast menu browsing, a search bar, cart and order management, affordable meal highlights, exclusive delivery for faculty members, and an integrated feedback/review box.

## Architecture & Flow

### Frontend (React.js)
- **Navigation Bar:** Quick links to `Menu`, `Orders`, and `About Us`, a real-time food search bar, shopping cart icon, and user profile icon.
- **Hero Section:** Prominent call-to-action ("Order Now") alongside featured campus dining visuals.
- **Highlights & Popular Items:** Value-prop cards (low-cost delivery for faculty, fresh & flavorful meals, budget-friendly pricing) and a "Our Popular Products" showcase.
- **Footer & Feedback:** Campus contact details (GCE Kannur, Mangattuparamba) and a built-in **Rate/Review** submission form.

### Backend & Database (Node.js, Express.js, MongoDB)
1. **Menu & Search:** Frontend fetches categorized food items and popular products from Express REST API endpoints backed by MongoDB Atlas / Mongoose.
2. **Cart & Ordering:** Authenticated users add items to the cart, confirm orders, and track status from the `Orders` view.
3. **Reviews:** Submitted ratings and feedback from the footer form are persisted via the backend API.

## UI Preview

![BiteBuddy Home Screen](BiteBuddy-Miniproject-main/bite-buddy.png)

## Technologies Used

- **Frontend:** React.js, HTML5, CSS3, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas, Mongoose

## Getting Started

### 1. Installation

Clone the repository and install dependencies for both the backend and frontend (adjust folder names if yours differ, e.g., `client/` and `server/`):

```bash
git clone [https://github.com/vishnukp08/BiteBuddy-College_Canteen.git](https://github.com/vishnukp08/BiteBuddy-College_Canteen.git)
cd BiteBuddy-College_Canteen

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
