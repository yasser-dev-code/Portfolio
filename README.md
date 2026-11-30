# Yasser Oussahel — Developer Portfolio

[Lire en français](README.fr.md)

A modern, bilingual developer portfolio created for **Yasser Oussahel**, a Full-Stack Developer based in Morocco. It presents verified projects, technical skills, education, contact links, and a downloadable CV in a fast static website.

**Live website:** <https://yasser-dev-code.github.io/Portfolio/>

## Features

- French-first interface with complete English translation
- Dark theme by default with a polished light alternative
- Language and theme preferences saved in `localStorage`
- Responsive navigation with active-section highlighting and a mobile menu
- Eight verified public GitHub projects with local fallback data
- Eight real project screenshots sourced from their repositories
- Download link for the final ATS-optimized PDF CV
- Professional profile photograph with an optimized display copy
- Accessible semantic structure, keyboard focus states, and reduced-motion support
- SEO, Open Graph, favicon, and bilingual metadata updates
- Pure static hosting compatible with GitHub Pages and the `/Portfolio/` base path

## Verified projects

1. [DocuMind](https://github.com/yasser-dev-code/DocuMind) — Python, FastAPI, RAG, Ollama, FAISS
2. [DataPilot](https://github.com/yasser-dev-code/DataPilot) — Python, Streamlit, Pandas, scikit-learn, Plotly
3. [TalentAI](https://github.com/yasser-dev-code/TalentAI) — Python, Django, NLP, scikit-learn, Bootstrap
4. [AgencyFlow](https://github.com/yasser-dev-code/AgencyFlow) — React, Node.js, Express, PostgreSQL, Prisma
5. [Maison Gourmet CMS](https://github.com/yasser-dev-code/small-business-website-cms) — React, Express, MongoDB, Mongoose
6. [RankPilot](https://github.com/yasser-dev-code/rankpilot-seo-auditor) — Python, Django, SQLite
7. [ClientFlow](https://github.com/yasser-dev-code/ClientFlow) — PHP, Laravel, MySQL, Blade
8. [Banque-En-Ligne](https://github.com/yasser-dev-code/Banque-En-Ligne) — Java, Swing, MVC, OOP

Project information is stored in [`js/projects.js`](js/projects.js), so the cards remain available without GitHub API access or visitor authentication.

## Technology stack

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)

There are no frameworks, npm packages, build tools, backend services, databases, or runtime dependencies.

## Run locally

You can open `index.html` directly in a browser. For behavior closest to GitHub Pages, serve the folder with any static server.

Using Python:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/>.

No installation or build command is required.

## CV download

The hero section links directly to the final PDF:

- `CV/CV_Yasser_Oussahel.pdf`

The standard HTML `download` link and relative path work locally and on GitHub Pages.

## Project structure

```text
Portfolio/
├── index.html
├── style.css
├── script.js
├── js/
│   ├── translations.js
│   └── projects.js
├── assets/
│   ├── icons/favicon.svg
│   └── images/
│       ├── yasser-oussahel.jpg
│       └── projects/
├── CV/
│   └── CV_Yasser_Oussahel.pdf
├── profile.jpg.png
├── README.md
├── README.fr.md
├── .gitignore
└── .nojekyll
```

The original profile photograph remains untouched at the repository root. The optimized JPEG is used by the website.

## GitHub Pages deployment

This repository is designed for direct branch deployment without a build step:

1. Open the repository **Settings**.
2. Select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/(root)` folder.
5. Save the configuration.

The expected URL is <https://yasser-dev-code.github.io/Portfolio/>.

## Quality checks

The project is checked for JavaScript syntax, UTF-8 encoding, translation coverage, unique HTML IDs, valid internal anchors, file references, CSS brace balance, project count, CV file signatures, static HTTP responses, and responsive breakpoint coverage.

## Author

**Yasser Oussahel** — Full-Stack Developer

- [GitHub](https://github.com/yasser-dev-code)
- [LinkedIn](https://www.linkedin.com/in/yasser-oussahel-b31127447/)
