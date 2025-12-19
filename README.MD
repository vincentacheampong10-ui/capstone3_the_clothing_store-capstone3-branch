EasyShop E-Commerce API
A Spring Boot shopping website backend with products, shopping cart, and user accounts.

What This Project Does
This is an online store API (the backend part) that lets users:
Browse and search for products
Add items to a shopping cart
Create and manage their profile
Admins can add, edit, or delete products

![Screenshot 2025-12-19 090428.png](../../../../../../Users/Student/Pictures/Screenshots/Screenshot%202025-12-19%20090428.png)

Bugs I Fixed
Bug 1: Products Showing Twice
Problem: When searching for products, some appeared multiple times.
What I Did: Fixed the database query to check both minimum AND maximum price correctly.
Bug 2: Update Product Not Working
Problem: Trying to update a product would create a new one instead.
What I Did: Changed the code to call the update function instead of create function.
Bug 3: Can't Delete Products
Problem: Got error when deleting products that are in someone's cart.

![Screenshot 2025-12-19 090458.png](../../../../../../Users/Student/Pictures/Screenshots/Screenshot%202025-12-19%20090458.png)

Technologies Used:

Spring Boot - Java framework for building the API
MySQL - Database to store all the data
JWT - For secure login tokens
Maven - Manages the project dependencies

Important Notes

Your shopping cart saves even after you logout
Passwords are encrypted for security
You need to be logged in for most features
Admins have extra powers to manage products

How to Use the API
Login First
POST http://localhost:8080/login
Send this:
json{
"username": "user",
"password": "password"
}

What You Need Before Starting

Java 17 (the programming language)
MySQL (the database to store information)
IntelliJ IDEA or another Java IDE (the program to write code)
Insomnia or Postman (to test the API)