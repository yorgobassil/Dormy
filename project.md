# Dormy MVP — Product Requirements Document

## 1. Product Overview

Dormy is a student housing platform that connects students searching for housing with owners who want to publish rooms, studios, or apartments.

The MVP focuses on one simple idea:

Users choose their account type at the beginning:
1. Student
2. Owner

Depending on the account type, Dormy launches a different experience inside the same app.

A student uses Dormy to search for housing.
An owner uses Dormy to publish and manage housing listings.

Dormy should feel simple, modern, trustworthy, and student-friendly.

---

## 2. Product Goal

The goal of the MVP is to create a simple working version of Dormy where:

- Students can create an account.
- Owners can create an account.
- Users are redirected to the correct platform depending on their account type.
- Owners can publish housing listings.
- Students can browse approved housing listings.
- Students can view listing details.
- Students can save listings to favorites.
- Owners can manage their own listings.
- Admins can approve or reject listings before they appear publicly.

The MVP should not include complex features like payments, bookings, in-app chat, reviews, or advanced maps.

---

## 3. Core Concept

Dormy is one app with multiple role-based experiences.

When a user first opens the app, they see a welcome page. From there, they choose whether they want to continue as a student or as an owner.

After authentication, Dormy identifies the user role and opens the correct platform.

The app roles are:

- Student
- Owner
- Admin

The role controls what the user sees and what actions they can perform.

---

## 4. User Roles

### 4.1 Student

A student is someone looking for housing.

Students need to:

- Browse available rooms, studios, and apartments.
- Search by location.
- Filter listings by price, housing type, furnished status, and gender preference.
- Open listing details.
- Save listings to favorites.
- Contact the owner directly.
- Manage their profile.

Students should only see listings that have been approved.

---

### 4.2 Owner

An owner is someone who wants to publish housing.

Owners need to:

- Create a housing listing.
- Upload photos.
- Add price, location, description, rules, and availability.
- Edit their own listings.
- Delete their own listings.
- See the approval status of each listing.

When an owner creates a listing, the listing should start as pending until approved by an admin.

---

### 4.3 Admin

An admin manages the quality and safety of Dormy.

Admins need to:

- View all listings.
- See pending listings.
- Approve listings.
- Reject listings.
- Delete inappropriate listings.

Approved listings appear publicly to students. Pending and rejected listings do not appear publicly.

---

## 5. Main User Flow

### 5.1 First-Time User Flow

The user opens Dormy.

They see a welcome screen with two main options:

- Continue as Student
- Continue as Owner

If they choose Student, they create a student account.

If they choose Owner, they create an owner account.

After signup, they are redirected to the platform that matches their role.

---

### 5.2 Returning User Flow

A returning user logs in with email and password.

Dormy checks the user’s role.

If the user is a student, they are sent to the student platform.

If the user is an owner, they are sent to the owner platform.

If the user is an admin, they are sent to the admin dashboard.

---

## 6. Main App Areas

### 6.1 Public Area

The public area includes:

- Welcome page
- Student signup
- Owner signup
- Login page

The welcome page introduces Dormy and explains the purpose of the platform.

The main message is:

“Find your student home faster.”

The subtitle is:

“Dormy helps students find rooms, studios, and apartments near their university.”

---

### 6.2 Student Platform

The student platform is focused on discovering housing.

It includes:

- Student home page
- Search and filters
- Listing cards
- Listing details page
- Favorites page
- Student profile page

The student home page shows approved housing listings only.

Each listing card should give students a quick preview of the housing option, including:

- Main photo
- Title
- Price
- Location
- Housing type
- Short description
- Save option
- View details option

The listing details page gives the full information about a housing option, including:

- Photos
- Title
- Price
- Location
- Description
- Housing type
- Furnished status
- Bedrooms
- Bathrooms
- Rules
- Availability date
- Owner contact information

For the MVP, contacting the owner happens directly through phone, email, or WhatsApp. Dormy does not need internal messaging yet.

The favorites page allows students to see the listings they saved.

---

### 6.3 Owner Platform

The owner platform is focused on publishing and managing listings.

It includes:

- Owner dashboard
- Add listing page
- Edit listing page
- Owner profile page

The owner dashboard shows all listings created by the current owner.

Each owner listing card should show:

- Main photo
- Title
- Price
- Location
- Listing status
- Edit option
- Delete option

Listing status can be:

- Pending
- Approved
- Rejected

The add listing page allows owners to publish a new housing option.

A listing includes:

- Title
- Description
- Monthly price
- Location
- Housing type
- Furnished status
- Number of bedrooms
- Number of bathrooms
- Gender preference
- Rules
- Availability date
- Photos
- Contact phone
- Contact email

When a listing is submitted, it starts with the status:

Pending

---

### 6.4 Admin Platform

The admin platform is simple in the MVP.

Admins can view all listings and manage their status.

The main admin actions are:

- Approve listing
- Reject listing
- Delete listing

Only approved listings are visible to students.

---

## 7. Data Model

### 7.1 Profiles

Each user should have a profile.

A profile includes:

- User ID
- Full name
- Email
- Role
- Phone number
- University name
- Company or agency name
- Creation date
- Update date

Role can be:

- student
- owner
- admin

---

### 7.2 Listings

Each housing listing includes:

- Listing ID
- Owner ID
- Title
- Description
- Price
- Location
- Housing type
- Furnished status
- Bedrooms
- Bathrooms
- Gender preference
- Rules
- Availability date
- Contact phone
- Contact email
- Status
- Creation date
- Update date

Housing type can be:

- Room
- Studio
- Apartment

Status can be:

- Pending
- Approved
- Rejected

---

### 7.3 Listing Images

Each listing can have photos.

A listing image includes:

- Image ID
- Listing ID
- Image URL
- Creation date

For the MVP, each listing can have between 1 and 5 images.

---

### 7.4 Favorites

Students can save listings.

A favorite includes:

- Favorite ID
- Student ID
- Listing ID
- Creation date

A student should not be able to save the same listing twice.

---

## 8. Permissions

### Student Permissions

Students can:

- View approved listings.
- View listing details.
- Save listings.
- Remove saved listings.
- Edit their own profile.

Students cannot:

- Create listings.
- Edit listings.
- Approve listings.
- Access owner dashboards.
- Access admin dashboards.

---

### Owner Permissions

Owners can:

- Create listings.
- Edit their own listings.
- Delete their own listings.
- View their own dashboard.
- Edit their own profile.

Owners cannot:

- Edit listings created by other owners.
- Approve listings.
- Access the admin dashboard.

---

### Admin Permissions

Admins can:

- View all listings.
- Approve listings.
- Reject listings.
- Delete listings.

---

## 9. Search and Filters

Students should be able to search and filter housing listings.

MVP filters:

- Location
- Maximum price
- Housing type
- Furnished status
- Gender preference

Only approved listings should appear in student search results.

---

## 10. Design Direction

Dormy should have a modern, simple, clean interface.

The design should feel:

- Trustworthy
- Student-friendly
- Minimal
- Professional
- Easy to use

Suggested style:

- Blue and white color palette
- Rounded cards
- Soft shadows
- Clear buttons
- Large readable text
- Mobile-first layout
- Simple navigation

Dormy should not feel overloaded. The MVP should prioritize clarity over complexity.

---

## 11. Navigation Structure

### Public Navigation

- Welcome
- Login
- Student Signup
- Owner Signup

### Student Navigation

- Home
- Favorites
- Profile
- Logout

### Owner Navigation

- Dashboard
- Add Listing
- Profile
- Logout

### Admin Navigation

- Admin Dashboard
- Listings
- Logout

---

## 12. MVP Scope

The MVP includes:

- Role-based signup
- Login
- Student platform
- Owner platform
- Admin approval
- Listings
- Listing details
- Favorites
- Basic profile pages
- Direct owner contact

---

## 13. Out of Scope for MVP

The MVP should not include:

- Online payments
- Booking system
- In-app chat
- Reviews and ratings
- Google Ads integration
- Boosted listings
- Advanced map system
- AI recommendations
- Complex analytics
- Document verification
- Subscription plans

These features can be added later after the first working version is complete.

---

## 14. Success Criteria

The MVP is successful when:

- A user can choose Student or Owner at signup.
- A student account opens the student platform.
- An owner account opens the owner platform.
- An admin account opens the admin dashboard.
- Owners can create housing listings.
- New listings are pending by default.
- Admins can approve or reject listings.
- Students only see approved listings.
- Students can view listing details.
- Students can save listings to favorites.
- Owners can edit and delete their own listings.
- The app works well on mobile and desktop.

---

## 15. Future Features

Possible future features include:

- Google Maps integration
- In-app messaging
- Booking requests
- Reviews and ratings
- Student verification
- Owner verification
- Listing boost system
- Google AdSense
- Push notifications
- Roommate matching
- Saved searches
- University-based recommendations
- Report listing button
- Advanced admin analytics

---

## 16. Product Vision

Dormy should become the easiest way for students to find housing near their university.

The first version should stay simple and focused.

The main experience should be:

For students:
“Open Dormy, search housing, save options, contact the owner.”

For owners:
“Open Dormy, publish a listing, wait for approval, manage your housing offers.”

The MVP should prove that the two-sided platform works before adding advanced features.