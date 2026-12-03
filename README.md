<p align="center">
  <img src="assets/showcase/cover.png" alt="Ability Beyond Disability: a national showcase for the talents of people with disabilities in Algeria" width="100%">
</p>

<h1 align="center">Ability Beyond Disability · رغم إعاقتي أبدع</h1>

<p align="center">
  A national showcase for the talents of people with disabilities in Algeria: talents, events and a gallery of their work, with an admin dashboard to curate it.
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black">
  <img alt="React" src="https://img.shields.io/badge/React_admin-20232A?logo=react&logoColor=61DAFB">
  <img alt="Arabic RTL" src="https://img.shields.io/badge/UI-Arabic_RTL-904d13">
  <img alt="Responsive" src="https://img.shields.io/badge/responsive-phone%20%7C%20desktop-6c2407">
</p>

---

## Overview

**رغم إعاقتي أبدع** ("Despite my disability, I create") gives talented people with disabilities across Algeria a place to be seen: their craft, their wilaya, their work, and the events where they exhibit and compete.

The project has two parts:

- **The public site** (`index.html`): a single right-to-left Arabic landing page with the Talent of the Week, national statistics, a talent carousel, upcoming events, a gallery and a newsletter sign-up. It is plain HTML, CSS and JavaScript with no build step.
- **The admin dashboard** (`AdminDashboard.jsx`): a React component for the team that runs the platform, used to review membership requests, schedule events, curate the gallery and choose the Talent of the Week.

## Key features

### Public site
- **Hero with Talent of the Week**: a featured person, their craft and wilaya, and calls to action to explore talents or showcase your own.
- **Animated statistics**: registered talents, represented wilayas, published works and national events, counting up on view.
- **Talent carousel**: cards with name, specialisation, location and tags.
- **Events**: a featured national event with venue and dates, upcoming workshops, exhibitions and competitions, and an **all events** dialog.
- **Gallery**: a creative showcase with hover effects and a **full gallery** dialog.
- **Newsletter** sign-up and footer.

### Admin dashboard
- **Overview**: pending requests, accepted talents, registered events and published works at a glance, with the latest requests and upcoming events.
- **Membership requests**: filter by status, read each applicant's bio, and approve or reject.
- **Events**: create, edit, feature and delete events with type, venue and date.
- **Gallery**: add and remove works with an artist and a colour treatment.
- **Talent of the Week**: edit who is featured, with initials and avatar colours.

## Visual showcase

> The admin screens use realistic mock data: 12 membership requests from across the wilayas (pending, approved and rejected), 8 events and 10 gallery works, loaded through the dashboard's own storage. The public site shows its own content.

### Walkthrough videos

| Desktop | Mobile |
| :---: | :---: |
| [▶ Desktop walkthrough (35s)](assets/showcase/demo-desktop.mp4) | [▶ Mobile walkthrough (23s)](assets/showcase/demo-mobile.mp4) |
| Landing page → all events → gallery → admin: approve a request → events → gallery → Talent of the Week | Landing page → talents → events → all-events dialog → gallery |

### Public site

| Screen | Desktop (1440×900) | Mobile (390×844) |
| --- | :---: | :---: |
| **Hero and Talent of the Week** | <img src="assets/showcase/desktop-home.png" width="480"> | <img src="assets/showcase/mobile-home.png" width="180"> |
| **Talents** | <img src="assets/showcase/desktop-talents.png" width="480"> | <img src="assets/showcase/mobile-talents.png" width="180"> |
| **Events** | <img src="assets/showcase/desktop-events.png" width="480"> | <img src="assets/showcase/mobile-events.png" width="180"> |
| **Gallery** | <img src="assets/showcase/desktop-gallery.png" width="480"> | <img src="assets/showcase/mobile-gallery.png" width="180"> |
| **All events dialog** | <img src="assets/showcase/desktop-all-events-dialog.png" width="480"> | <img src="assets/showcase/mobile-all-events-dialog.png" width="180"> |
| **Gallery dialog** | <img src="assets/showcase/desktop-gallery-dialog.png" width="480"> | <img src="assets/showcase/mobile-gallery-dialog.png" width="180"> |

Full-page capture of the landing page: [desktop-home-full.png](assets/showcase/desktop-home-full.png)

### Admin dashboard (desktop)

| Overview | Membership requests |
| :---: | :---: |
| <img src="assets/showcase/desktop-admin-overview.png" width="440"> | <img src="assets/showcase/desktop-admin-requests.png" width="440"> |
| **Events** | **Gallery** |
| <img src="assets/showcase/desktop-admin-events.png" width="440"> | <img src="assets/showcase/desktop-admin-gallery.png" width="440"> |
| **Talent of the Week** | |
| <img src="assets/showcase/desktop-admin-talent-of-the-week.png" width="440"> | |

<details>
<summary><b>Full-page admin captures</b></summary>

[Overview](assets/showcase/desktop-admin-overview-full.png) ·
[Requests](assets/showcase/desktop-admin-requests-full.png) ·
[Events](assets/showcase/desktop-admin-events-full.png) ·
[Gallery](assets/showcase/desktop-admin-gallery-full.png) ·
[Talent of the Week](assets/showcase/desktop-admin-talent-of-the-week-full.png)

</details>

## Tech stack

| Part | Choice |
| --- | --- |
| Public site | HTML5, CSS3 (custom properties, grid, media queries), vanilla JavaScript for the carousels, counters and dialogs |
| Typography | Tajawal from Google Fonts |
| Admin | A single React component (`AdminDashboard.jsx`) with inline styles and `lucide-react` icons |
| Admin persistence | An async key-value store at `window.storage` (see below) |

## Getting started

### Public site

No build step. Serve the folder and open it:

```bash
git clone https://github.com/tellihatem/AbilityBeyondDisability.git
cd AbilityBeyondDisability
python3 -m http.server 8080
```

Then open <http://localhost:8080>. Or with Docker:

```bash
docker run --rm -p 8080:80 -v "$PWD":/usr/share/nginx/html:ro nginx:alpine
```

### Admin dashboard

`AdminDashboard.jsx` is a standalone component (`export default function App()`). Drop it into any React 18+ app with `lucide-react` installed and render it:

```jsx
import AdminDashboard from './AdminDashboard.jsx';
createRoot(document.getElementById('root')).render(<AdminDashboard />);
```

It persists its data through an async key-value store at `window.storage`, where `get(key)` resolves to `{ value }` and rejects when the key is missing. Outside a runtime that provides one, a `localStorage` shim is enough:

```js
window.storage = {
  async get(k) { const v = localStorage.getItem(k); if (v === null) throw new Error('missing'); return { value: v }; },
  async set(k, v) { localStorage.setItem(k, v); },
};
```

Without the store it still renders, using its built-in sample data.

## Known issues

- **Two images are dead links.** The Talent of the Week portrait and the featured gallery artwork point at `https://www.figma.com/api/mcp/asset/…` URLs, which are temporary Figma exports and now return 404. The captures above use stand-in illustrations; replace both `src` attributes with images committed under `assets/` to fix it for good.
- **The admin dashboard is desktop-only.** Its sidebar is fixed at 220px and it has no phone layout.

## Project structure

```text
AbilityBeyondDisability/
├── index.html            # The public site: markup, styles and scripts in one file
├── AdminDashboard.jsx    # The admin dashboard component
├── README.md
└── assets/showcase/      # Screenshots, videos and cover for this README
```

---

<p align="center">Built by <a href="https://thodz.com">THODZ SOLUTIONS</a> · case study: <a href="https://thodz.com/en/work/ability-beyond-disability">thodz.com/en/work/ability-beyond-disability</a></p>
