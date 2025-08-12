
# Advanced Landing Page

This project is part of the 4-Avanced Landing Page module at the UI Internship at Grid Dynamics.

Link to the Figma doc: 

https://www.figma.com/design/giCxoSQWgRpiCsGVT0AhEH/Hounter--M5

Link to the Jira project:

https://ui-internship-wasyluk.atlassian.net/jira/software/projects/ALP/summary


## Run Locally

Clone the project

```bash
  git clone git@gitlab.griddynamics.net:mwasyluk/advanced-landing-page.git
```

Go to the project directory

```bash
  cd advanced-landing-page
```

Install dependencies

```bash
  npm install
```

Start the server

```bash
  npm run dev
```


## Tech Stack

**FrontEnd:** HTML, SCSS, JavaSript

**Minification and SCSS Compiler:** Gulp

## Project Structure

advanced-landing-project/
│── index.html
│
├── /scss
│   ├── main.scss
│   ├── _variables.scss
│   ├── _globals.scss
│   ├── _layout.scss
│   ├── _base.scss
│   ├── /components
│   ├── /pages
│       └── _base.scss
│
├── /css
│
├── /js
│   ├── api.js
│   ├── ui.js
│   ├── main.js
│   └── utils.js
├── /data
│   ├── featured.js
│   ├── recommended.js
│   └── listings.json
│
├── gulpfile.js
└── package.json
