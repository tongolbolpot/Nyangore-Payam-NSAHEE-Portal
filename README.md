# Nyangore Payam & NSAHEE Portal

A self-contained web portal for **Nyangore Payam** (Ulang County, Upper Nile State) and the **Nyangore Students Association for Higher Education and Excellence (NSAHEE)**. It brings together scholar tracking, NSAHEE board profiles, Boma map views, future planning notes, community dispatches, an expanded historical & vision chronicle, theme customization, and an interactive Live Chat AI assistant.

## Key Features

- **Dashboard & Component Playground:** Live clock (Local/EAT or UTC), light/dark surface toggle, accent swatches and random theme generator, motion pause toggle, live scholar growth chart, and quick scholar search.
- **Scholars Directory:** Filter scholars by academic tier (*Ongoing*, *Graduated*, *Master*, *PhD*) or search by name, field, university, or Boma, open detailed profiles, and register new scholars.
- **NSAHEE Board:** View executive and advisory portfolios, add board members, and upload custom portrait images.
- **Map & Views:** Explore settlements and corridors across Nyangore Payam (*Chok*, *Panadi*, *Wech Dengnyang*, *Tenyder*, and *DhuongJang*) and attach field site photos.
- **Future Plan & News:** Track development initiatives, write and save local field/planning notes, and publish community updates.
- **History & Vision:** Long-form chronicle covering Nyangore Payam's Sobat basin setting, customary governance, resilience, higher education, and strategic pillars.
- **Live Chat AI Assistant:** Floating chat widget that greets visitors and answers questions about Nyangore Payam, Ulang County, NSAHEE, scholars, future plans, and general topics.
- **Local Storage & Self-Contained Export:** Persists changes in browser `localStorage` and supports exporting a standalone HTML snapshot or JSON backup from the **Admin** tab.

## Running & Publishing on GitHub

1. **Create a Repository:** Create a new repository on GitHub and upload your `index.html` file (or rename your exported portal HTML file to `index.html`).
2. **Enable GitHub Pages:** In your repository **Settings → Pages**, set the source branch to `main` (root `/`) and save to publish the site.
3. **Local Preview:** Open `index.html` directly in any modern web browser—no build step or external server is required beyond fonts and Tailwind CSS if online.

## Notes on Data & Privacy

- All scholars, board members, notes, uploaded images, and chat history created in the browser are stored locally on your device (`localStorage`) unless exported via **Admin → Download Snapshot HTML** or **Download JSON Backup**.
