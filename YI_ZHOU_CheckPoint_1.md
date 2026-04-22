# Project Spec — Academic Portfolio Website

**Solo Project**

## Idea

I'm planning to build a personal academic portfolio website for a finance professor at SFSU. The site will display research, publications, awards, and service, while also integrating real-time financial and art market data to make it a useful daily tool for students, colleagues, and collaborators.

The main motivation is that most academic personal pages are outdated, hard to navigate, and visually dull. This project aims to create something that looks professional, loads quickly, and gives visitors--students, researchers--quick access to the things they actually care about.

## User Stories

1. As an undergraduate student considering SFSU's finance program, I want to quickly browse a professor's recent publications and research interests so that I can decide whether to reach out about advising or collaboration.

2. As a fellow researcher or collaborator, I want to find a professor's full publication list and contact information in one place so that I can easily connect about publications or potential projects.

3. As a university, college or department admin, I want to view publications, awards, and service in one place, so that I can evaluate faculty contributions efficiently.

## Acceptance Criteria

1. When the user clicks a navigation button, the app shows only the corresponding section without reloading the page, and the correct section is restored if the user refreshes.

2. When the Research page loads, the app dynamically renders each publication with its year, journal, linked title, and authors from a JavaScript data array--no hard-coded HTML.

## Frameworks, APIs, and Data

- **Frankfurter API**--free REST API for live foreign exchange rates (no key needed)

- **Yahoo Finance API**--live stock and ETF quotes for the Markets page

- **EmailJS**--client-side email delivery for the contact form

- **Firebase / Firestore** --backend database for the real-time guestbook feature

## Mockups

**Page 1--Biography **: Scrolling live currency ticker bar at the top. Nav bar with section buttons. Professor photo on the left, short bio and current position on the right.

**Page 2--Publications **: Dynamically rendered publication list sorted by year. Each entry shows year, journal name, linked title, and authors. 

**Page 3--Markets **: Quote cards grid, FX ticker at top, art auction section below 

**Page 4--Contact**: Form with Name, Email, Subject, and Message fields. 

