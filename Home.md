# WRNL Volunteer Attendance Portal WebApp

## Overview
The WRNL Volunteer Attendance Portal WebApp provides a centralised platform for displaying volunteer attendance data and tracking total volunteer hours. It is designed to provide a convenient view of session participation and volunteer contributions.

## Components

### Frontend
- **Function:** The frontend facilitates user interaction and visual presentation of attendance data.
- **Technology:** Developed using HTML, CSS, and JavaScript, with all assets and code stored in a GitHub repository.
- **Key Role:** The frontend captures user input (e.g., volunteer name) and queries the backend for relevant attendance data, which is dynamically rendered on the user interface. It communicates with the backend via API calls to retrieve data.

### Backend
- **Function:** The backend processes frontend requests, retrieves necessary data from Google Sheets via Google Apps Script, and serves it to the frontend.
- **Technology:** Built using Python (Flask), with the application code stored in a GitHub repository and deployed on **Render**.
- **Key Role:** The backend is responsible for processing requests, querying data from Google Sheets, and ensuring the frontend receives accurate, up-to-date information. The backend code is stored in a GitHub repository, allowing for version control and seamless collaboration. 

### Google Sheets Integration
- **Function:** Google Sheets acts as the real-time data store for volunteer attendance records.
- **Key Role:** All volunteer-related data, including volunteer data and session information, is stored in Google Sheets. The Google Sheets integration provides the WRNL organising committee with a no-code solution for updating volunteer attendance entries. The Google Apps Script facilitates data access and retrieval, enabling the backend to query the sheet for real-time information.


### GitHub Integration
- **Function:** GitHub serves as the code repository for both frontend and backend components, facilitating version control, collaboration, and deployment.
- **Key Role:** The GitHub repository stores the complete source code for the web application, including HTML files (frontend) and Python scripts (backend). This ensures that code changes are tracked, and the latest updates can be easily deployed to the live application. Static assets, such as images, are also hosted on GitHub.

### Render
- **Function:** Render is used to deploy and host the backend Flask application.
- **Key Role:** Render fetches the application code from the connected GitHub repository and runs the Flask app in a production environment. It manages backend logic, handles API requests, and interfaces with Google Apps Script to retrieve data from Google Sheets, ensuring that the frontend is provided with up-to-date information in real time.

## Portal Link
- [Access the Portal](https://wearenotlemons.onrender.com/)