# Payroll Management System

A console-based Payroll Management System developed in Java to demonstrate the practical application of Object-Oriented Programming (OOP) principles. The project provides a simple payroll solution capable of managing different employee types and calculating salaries through runtime polymorphism.

## Overview

This project was built as part of a structured learning journey in Java to strengthen understanding of object-oriented design, abstraction, inheritance, encapsulation, and polymorphism. It serves as a foundational implementation of a payroll system using clean and modular class design.

## Features

* Add employees to the payroll system
* Remove employees using their unique employee ID
* Display employee information
* Calculate salaries based on employee type
* Support for both Full-Time and Part-Time employees

## Technologies Used

* Java
* Object-Oriented Programming (OOP)
* Java Collections Framework (`ArrayList`)

## OOP Concepts Demonstrated

* **Abstraction** through an abstract `Employee` class
* **Inheritance** using specialized employee types
* **Polymorphism** via overridden salary calculation methods
* **Encapsulation** using private data members and public accessors
* Constructor chaining using `super()`
* Method overriding

## Project Structure

```text
.
├── Main.java
└── README.md
```

## Getting Started

### Prerequisites

* Java Development Kit (JDK 8 or later)

### Compile

```bash
javac Main.java
```

### Run

```bash
java Main
```

## Sample Output

```text
Initial Employee Details:
Employee [name = Employee A, id = 1, salary = 100000.0]
Employee [name = Employee B, id = 2, salary = 16000.0]

Removing Employee

Remaining Employee Details:
Employee [name = Employee A, id = 1, salary = 100000.0]
```

## Learning Outcomes

This project provided hands-on experience with:

* Applying core Object-Oriented Programming concepts
* Designing reusable and extensible class hierarchies
* Managing collections using the Java Collections Framework
* Building modular and maintainable Java applications
* Implementing runtime polymorphism in a practical use case

## Future Enhancements

* Interactive menu-driven interface
* Employee search and update functionality
* Persistent data storage using files or a database
* Exception handling and input validation
* Additional employee categories and payroll features

## License

This project is intended for educational and learning purposes.
