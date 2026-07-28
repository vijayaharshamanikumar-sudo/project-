# Online Code Editor

## Project Description

The Online Code Editor is a simple web application that allows users to write HTML, CSS, and JavaScript code in separate editors and view the output instantly in a Live Preview section. This project is designed for beginners to practice web development in an easy and interactive way.

## Features

- HTML Editor
- CSS Editor
- JavaScript Editor
- Live Preview
- Run Button
- Clear Button
- Simple and User-Friendly Interface

## Technologies Used

- HTML
- CSS
- JavaScript

## Project Structure

```
Online-Code-Editor/
│── index.html
│── style.css
│── script.js
│── README.md
```

## How to Run the Project

1. Download or copy the project files.
2. Open the project folder.
3. Double-click **index.html** or open it in any web browser.
4. The Online Code Editor will open.
5. Enter your code in the editor panels.
6. Click the **Run** button to view the output.
7. Click the **Clear** button to remove all code and start again.

## Working

1. Open the website.
2. Enter code in the editors.
3. Click **Run**.
4. The application displays the output in the Live Preview section.
5. Edit the code if required and click **Run** again.
6. Use **Clear** to reset the editors.

## Advantages

- Easy to use
- Beginner-friendly
- Instant output
- No software installation required
- Helps students practice web development

## Applications

- Learning HTML, CSS, and JavaScript
- Student mini projects
- Web development practice
- Teaching and demonstrations

## Future Enhancements

- Dark Mode
- Save Code
- Download Code
- Share Code
- Multiple Themes

## Conclusion

The Online Code Editor is a simple and useful web application for learning and practicing web development. It allows users to write code, execute it, and view the results immediately in the browser, making the learning process faster and more interactive.

## Author

Name: ___________________

College: ___________________

Course: ___________________


# Smart Resume Builder with AI Suggestions

## Overview

Smart Resume Builder is a full-stack web application that helps users create professional resumes quickly. The application includes AI-powered suggestions to improve resume content, a live resume preview, PDF export, and secure user authentication.

## Features

- User Registration
- User Login
- Create Resume
- Edit Resume
- Delete Resume
- Live Resume Preview
- AI Resume Suggestions
- Download Resume as PDF
- Save Resume to Database
- Responsive Design

## Technologies Used

### Frontend
- React.js
- Tailwind CSS
- HTML5
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### AI Integration
- OpenAI API

### Authentication
- JWT Authentication

### PDF Export
- html2pdf.js

## Project Structure

```
smart-resume-builder/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── README.md
└── .gitignore
```

## Installation

### Clone the repository

```
git clone https://github.com/yourusername/smart-resume-builder.git
```

### Frontend

```
cd client

npm install

npm run dev
```

### Backend

```
cd server

npm install

npm start
```

## Database

Create a MongoDB database and add your connection string to the `.env` file.

Example:

```
MONGODB_URI=your_mongodb_connection_string
```

## OpenAI API

Create an API key from OpenAI and add it to the `.env` file.

```
OPENAI_API_KEY=your_api_key
```

## Application Workflow

1. Register a new account.
2. Log in securely.
3. Create a new resume.
4. Fill in personal, educational, and professional details.
5. Generate AI suggestions.
6. Preview the resume.
7. Download the resume as a PDF.

## Future Improvements

- Multiple resume templates
- Resume sharing
- Cover letter generator
- AI interview preparation
- Resume scoring
- Cloud storage
- Portfolio integration
- Multi-language support

## Author

Developed as a full-stack React.js, Node.js, MongoDB, and OpenAI project.
