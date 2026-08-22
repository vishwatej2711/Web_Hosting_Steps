🚀 Full-Stack Website Hosting Guide

This guide is for a typical project with:

Frontend → React / Vite
Backend  → Node.js / Express
Database → MongoDB
Images   → Cloudinary (optional)

Recommended production setup:

GitHub
  │
  ├── Frontend → Vercel
  │
  └── Backend  → Render
                    │
                    ├── MongoDB Atlas
                    │
                    └── Cloudinary
1. Prepare the Project

Assume the project structure is:

project/
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── .env
│
└── backend/
    ├── src/
    ├── package.json
    └── .env

Make sure both applications work locally before hosting.

2. Backend — Prepare for Hosting
2.1 Use the hosting-provided PORT

Do not hardcode the production port.

Use:

const PORT = parseInt(process.env.PORT || "5000", 10);

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server running on ${PORT}`);
});

Important:

process.env.PORT

must be used because Render provides the production port.

Also use:

0.0.0.0

instead of only:

localhost
3. Backend Environment Variables

Create a local:

backend/.env

Example:

PORT=5000

MONGODB_URI=mongodb://localhost:27017/my_database

JWT_SECRET=your_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

Only add variables that your project actually uses.

4. Protect .env

Add to .gitignore:

node_modules/
.env
.env.local
dist/

Never push:

backend/.env
frontend/.env

to GitHub.

Production secrets will be entered directly into Render/Vercel environment settings.

5. Create MongoDB Atlas

Before deploying the backend, create your production database in MongoDB Atlas.

You need:

1. Atlas account
2. Project
3. Cluster
4. Database user
5. Database password
6. Connection string

MongoDB requires both a database user and an allowed network source for application connections.

Your production connection string will look like:

mongodb+srv://username:password@cluster.mongodb.net/database_name

Keep this connection string private.

6. Deploy the Backend First

Deploy the backend to Render before deploying the frontend.

This is important because the frontend needs the backend's production URL.

Create a Render Web Service connected to your GitHub repository.

If your repository is:

project/
├── frontend/
└── backend/

set:

Root Directory:
backend

Render supports deploying a service from a specific directory in a repository.

7. Render Build Configuration

For a typical TypeScript Express backend:

Root Directory
backend
Build Command
npm install && npm run build
Start Command
npm start

For example, if package.json contains:

"scripts": {
  "build": "tsc",
  "start": "node dist/index.js"
}

the above commands will work.

8. Add Backend Environment Variables to Render

Go to:

Render
→ Backend Service
→ Environment
→ Environment Variables

Add the production values.

Example:

MONGODB_URI
mongodb+srv://username:password@cluster.mongodb.net/database_name
JWT_SECRET
your_production_secret

If using Cloudinary:

CLOUDINARY_CLOUD_NAME
your_cloud_name
CLOUDINARY_API_KEY
your_api_key
CLOUDINARY_API_SECRET
your_api_secret
Do not normally add:
PORT=5000

Render provides the PORT for the web service; your application should read process.env.PORT.

9. Configure MongoDB Atlas for Render

This is a very important step.

Your backend is now running on Render, so MongoDB Atlas must allow connections from Render.

Render provides outbound IP ranges for its services. These ranges depend on the Render service's region.

Go to your Render backend:

Render
→ Backend Service
→ Connect
→ Outbound

Copy the outbound IP ranges shown there.

Save these somewhere

For example, keep a private deployment note:

Production Backend:
Render

Render Region:
<region>

Render Outbound IP Ranges:
<range 1>
<range 2>
<range 3>
...

Don't guess these IPs. Copy the ranges shown by Render for that service.

10. Add Render IP Ranges to MongoDB Atlas

Go to:

MongoDB Atlas
→ Security
→ Network Access
→ IP Access List
→ Add IP Address

Add the Render outbound IP ranges you copied.

Example:

<Render CIDR range>
Description:
Render Backend

Repeat for the required ranges.

MongoDB Atlas only permits client connections from addresses/CIDR ranges in the project's IP access list.

Important

You are allowing:

Render Backend
      ↓
MongoDB Atlas

You are not allowing the customer's phone directly to MongoDB.

The customer never connects directly to Atlas.

11. Test the Backend

After deployment, check Render logs.

You want to see something similar to:

Build successful
MongoDB database connected successfully
Express server running on <Render port>
Service is live

If you get:

MongooseServerSelectionError
Could not connect to any servers

check these first:

1. MONGODB_URI
2. MongoDB username/password
3. MongoDB Atlas Network Access
4. Render outbound IP ranges
5. Database user permissions

Once MongoDB connects successfully, finish the backend setup before moving to the frontend.

12. Save the Backend URL

After Render successfully deploys, you get a URL such as:

https://your-backend.onrender.com

Save it.

Your API base URL might be:

https://your-backend.onrender.com/api

depending on how your Express routes are configured.

For example:

Backend:
https://your-backend.onrender.com

API:
https://your-backend.onrender.com/api

This URL is now required by the frontend.

13. Configure the Frontend API URL

Do not leave the frontend permanently pointing to:

http://localhost:5000/api

Use an environment variable.

For Vite:

const API_URL =
  import.meta.env.VITE_API_URL ||
  "http://localhost:5000/api";

Local:

VITE_API_URL=http://localhost:5000/api

Production:

VITE_API_URL=https://your-backend.onrender.com/api
14. Configure CORS

Your production frontend and backend will normally have different domains:

Frontend:
https://your-app.vercel.app

Backend:
https://your-backend.onrender.com

Configure the backend CORS accordingly.

Example:

app.use(cors({
  origin: [
    "http://localhost:5173",
    "https://your-app.vercel.app"
  ]
}));

Use your actual production frontend URL.

15. Deploy the Frontend

Now deploy the frontend to Vercel.

If the repository is:

project/
├── frontend/
└── backend/

set:

Root Directory:
frontend

This is important.

Otherwise Vercel may try to build the repository root and give errors such as:

404 NOT_FOUND
16. Configure Vercel Environment Variable

Go to:

Vercel
→ Project
→ Settings
→ Environment Variables

Add:

Name:
VITE_API_URL

Value:

https://your-backend.onrender.com/api

Select:

Production

and any other environment where you want the variable available.

17. Configure Frontend Build

For a normal Vite React application:

Root Directory:
frontend
Build Command:
npm run build

Vercel normally detects the framework and output directory automatically.

18. If Vercel Gives an npm Dependency Error

A common error is:

ERESOLVE
Could not resolve dependency

If the project's peer dependencies conflict, configure:

Install Command
npm install --legacy-peer-deps
Build Command
npm run build

So Vercel performs:

Install dependencies
        ↓
npm install --legacy-peer-deps
        ↓
Build
        ↓
npm run build
        ↓
Deploy

Use this only when the project's dependency tree actually requires it.

19. Final Production Connection

After everything is deployed:

                     USER
                       │
                       ▼
              ┌────────────────┐
              │ Vercel         │
              │ React Frontend │
              └───────┬────────┘
                      │
                      │ HTTPS API
                      ▼
              ┌────────────────┐
              │ Render         │
              │ Express API    │
              └───────┬────────┘
                      │
                ┌─────┴──────┐
                ▼            ▼
        ┌─────────────┐ ┌─────────────┐
        │ MongoDB     │ │ Cloudinary  │
        │ Atlas       │ │ Images      │
        └─────────────┘ └─────────────┘
20. Cloudinary Setup — If Images Are Used

If your application has image uploads:

Create a Cloudinary account and obtain:

CLOUDINARY_CLOUD_NAME
CLOUDINARY_API_KEY
CLOUDINARY_API_SECRET

Put them in:

Render → Environment Variables

Do not put the Cloudinary API secret in the React frontend.

Typical flow:

Frontend
   ↓
Backend
   ↓
Cloudinary
   ↓
Image URL
   ↓
MongoDB

MongoDB stores the image URL rather than the image itself.

21. Final Environment Variable Checklist
Backend — Render
MONGODB_URI
JWT_SECRET                  ← if authentication exists
CLOUDINARY_CLOUD_NAME       ← if Cloudinary is used
CLOUDINARY_API_KEY          ← if Cloudinary is used
CLOUDINARY_API_SECRET       ← if Cloudinary is used

PORT is normally provided by Render.

Frontend — Vercel
VITE_API_URL

Example:

VITE_API_URL=https://your-backend.onrender.com/api
22. Important Information to Save for Every Project

After deployment, keep a small private deployment record:

PROJECT: My Project

GitHub:
<repository>

Frontend:
<vercel URL>

Backend:
<render URL>

API:
<backend URL>/api

MongoDB:
Atlas cluster name

MongoDB Database:
<database name>

Render Region:
<region>

Render Outbound IP Ranges:
<copy all ranges here>

Cloudinary:
<cloud name>

Frontend Root Directory:
frontend

Backend Root Directory:
backend

Do not save passwords, API secrets, JWT secrets, or the full MongoDB connection string in this note.

23. Future Code Changes

Once everything is connected, you normally do not repeat the hosting setup.

If you change code:

Change code
     ↓
Push to GitHub
     ↓
Vercel → frontend deployment
Render → backend deployment

You only need to manually change hosting settings when you change things such as:

Environment variables
Build commands
Root directory
Database
Cloudinary configuration
Deployment settings

For a normal frontend/backend code change, the connected Git deployments handle the new deployment.

⭐ Complete Hosting Order

This is the short version to remember:

1. Prepare backend
       ↓
2. Use process.env.PORT
       ↓
3. Listen on 0.0.0.0
       ↓
4. Create MongoDB Atlas
       ↓
5. Create database user
       ↓
6. Get MongoDB connection URL
       ↓
7. Deploy BACKEND to Render
       ↓
8. Set Render Root Directory = backend
       ↓
9. Set Render Build/Start commands
       ↓
10. Add backend environment variables
       ↓
11. Get Render outbound IP ranges
       ↓
12. Add Render IP ranges to MongoDB Atlas
       ↓
13. Verify MongoDB connection
       ↓
14. Get Render backend URL
       ↓
15. Put backend URL into frontend VITE_API_URL
       ↓
16. Configure CORS
       ↓
17. Deploy FRONTEND to Vercel
       ↓
18. Set Vercel Root Directory = frontend
       ↓
19. Set VITE_API_URL in Vercel
       ↓
20. Fix dependency install command if required
       ↓
21. Deploy
       ↓
22. Test complete application
The most important rule

Always deploy and verify the backend first.

Because you need this:

Render Backend URL
        ↓
Frontend VITE_API_URL
        ↓
Vercel Frontend

And for MongoDB:

Render Outbound IP Ranges
        ↓
MongoDB Atlas Network Access
        ↓
Render Backend
        ↓
MongoDB Atlas

That is the complete reusable process you were looking for.
