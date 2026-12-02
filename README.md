# Blog of Open Source

A modern, fully responsive technical blogging website built with **HTML5** and **CSS3** only. No JavaScript, no frameworks—pure static site suitable for GitHub Pages.

## Live Site
https://tholkappiyan-vst.github.io/blogofopensource/

## Purpose

This website is a personal technical publication where I share practical software engineering knowledge gained from building projects, solving real‑world problems, and contributing to open source. Every article links to its corresponding GitHub repository for deeper exploration.

## Features

- Fully responsive design (mobile‑first)
- Clean, professional typography with large white spaces
- Dark blue & white color palette inspired by Baeldung, Martin Fowler, Refactoring Guru, InfoQ, Medium Engineering, Netflix Tech Blog
- Semantic HTML5 with Flexbox and CSS Grid layouts
- Hover effects, sticky navigation, accessible colors
- No JavaScript or external dependencies
- Ready to host on GitHub Pages

## Folder Structure

```
blogofopensource/
├── index.html          # Home page – hero, featured, latest, categories, why, recent, newsletter
├── articles.html       # Listing of all articles with filters
├── about.html          # About page – philosophy, learning in open source
├── style.css           # Stylesheet – layout, typography, responsive breakpoints
├── README.md           # This file
```

## Deployment using GitHub Pages

1. Push this repository to GitHub (or ensure it's in a repo named `<username>.github.io` or `<repo-name>`).
2. In the repository settings, go to **Pages**.
3. Under **Source**, select the `main` branch (or `master`) and the `/` (root) folder.
4. Save. GitHub will provide a URL like `https://<username>.github.io/<repo-name>/`.
5. The site will be live within a minute.

## How to Publish New Articles

1. Create a new markdown or HTML file for your article (you can keep it in a dedicated `articles/` folder if you prefer).
2. Add an entry to `articles.html` (or generate it via a script) with:
   - Cover image placeholder (or actual image)
   - Title, short summary, technology, difficulty, published date, estimated reading time
   - A “Read on GitHub” button linking to the article’s source repository.
3. Optionally, feature the article on `index.html` by adding a card to the **Featured** or **Latest** sections.
4. Commit and push; GitHub Pages will rebuild automatically.

## License

This project is open source and available for personal or educational use. Feel free to fork, adapt, and share.

---

*Built with ❤️ for the open‑source community.*