# Inquiry Management System (Java)

A comprehensive Client-Server application implemented in Java, demonstrating network programming, multi-threaded processing, and system architecture.

## Description
This project simulates a robust client-server system designed to manage and process user inquiries. The server handles data management and inquiry status, while the client interface allows for real-time interaction and tracking.

## Technical Features
* **Socket-based Communication:** Implementation of TCP/IP Sockets for reliable data exchange.
* **Inquiry Management:** Full cycle of sending, processing, and following up on inquiries.
* **Server-side Processing:** Dedicated logic for handling multiple concurrent data requests.
* **Data Integrity:** Utilization of Object Serialization for efficient transmission of data structures.

## Technologies Used
* **Language:** Java (SE)
* **Networking:** Sockets (TCP/IP)
* **Data Handling:** Object Serialization

## Project Structure
The repository is organized into two main components:
* **server/**: Server-side logic, socket listener, and inquiry processing.
* **client/**: Client interface and communication bridge.

## Installation and Execution
1. **Clone the repository:**
   `git clone https://github.com/yaelcohen-dev/inquiry-management-java.git`

2. **Run the Server:**
   Navigate to the server directory and execute the main Server class to begin listening for client connections.

3. **Run the Client:**
   Navigate to the client directory and execute the Client class to interact with the system.

---
*Developed as part of Software Engineering studies. This project was originally managed via Bitbucket (Server and Client repositories); the full development history is maintained in the original source.*
