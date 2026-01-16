UVA SMART Parking (CS4750 Final Project)

UVA SMART Parking is a Django web application for managing campus parking data and workflows, including users, vehicles, parking lots/zones, parking sessions, favorites, events, and occupancy reports. The application persists data in a hosted MySQL database and is deployed as a web service.

Live Demo
- Web App: https://cs4750-final-project.onrender.com/

Tech Stack
- Backend: Django (Python)
- Database: MySQL (hosted on Aiven)
- Hosting: Render (web app) + Aiven (database)
- Security: DB credentials are provided via environment variables; Aiven connections use a CA certificate (ca.pem)

Local Setup (high level)
1) Create and activate a virtual environment
2) Install dependencies
3) Create a .env file with DB_NAME, DB_USER, DB_PASS, DB_HOST, DB_PORT
4) Ensure ca.pem is present for SSL database connectivity
5) Run migrations and start the Django server

Deployment Notes
- Deploy by pushing to the main branch and triggering a Render deploy.
- Render runs: python manage.py runserver 0.0.0.0:$PORT
- The service may “sleep” after inactivity, so the first load can take time.

My Contributions
- Database schema design and normalization across core entities (users, vehicles, lots/zones, sessions, favorites, occupancy, events)
- Backend implementation of key workflows (authentication, session handling, vehicle management, parking sessions)
- Database integrity and security work (constraints, procedures/triggers, least-privilege DB user, parameterized queries, CSRF/session protections)
