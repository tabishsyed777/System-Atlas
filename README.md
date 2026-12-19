# System Atlas

**A local-first architecture mapping workspace for traceable requirements, components, interfaces, owners, and dependency links.** Map the system before you change it, then hand the portable model to the next tool in the delivery flow.

## What it does

- Create and edit requirement, component, and interface records.
- Assign ownership and connect records with dependency links.
- Search and filter the system map.
- Save the current map in this browser and export a versioned JSON file.
- Hand the exported map to [Change Radar](https://github.com/tabishsyed777/Change-Radar) for a dependency impact review.

## Run it

Open `index.html` in a current browser. There is no build step, server, account, or external service. The app stores the map in browser `localStorage`; use **Export system map** to keep a portable backup or move it to another machine.

## Data format

Exports use the `system-atlas` schema, version `1`. Each item has an ID, type, title, owner, details, and an array of dependency IDs. The bundled starter records are illustrative; replace them with your real system model before using an impact report in a review.

## Scope

System Atlas is a manually maintained map. It does not discover architecture from source code, validate dependency direction, or enforce requirement coverage. The quality of downstream impact analysis depends on keeping this model accurate.

## Related projects

- [Change Radar](https://github.com/tabishsyed777/Change-Radar) — trace modeled dependencies from a proposed change.
- [Release Ledger](https://github.com/tabishsyed777/Release-Ledger) — record verification owners, outcomes, and evidence.

Released under the MIT License.

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["System-Atlas"]
    root --> n0["app.js: JavaScript module"]
    root --> n1["index.html: Web application entry page"]
    root --> n2["style.css: Stylesheet"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `System-Atlas` |
| **Status** | Active repository |
| **Files (tracked scope)** | 6 |
| **Primary Languages** | HTML (1), CSS (1), JavaScript (1) |
| **Tests** | None detected |
| **CI / Workflows** | Not configured |
| **License** | Present (`LICENSE`) |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `.gitignore` | File | 1 | Git ignore rules |
| `app.js` | File | 1 | JavaScript module |
| `index.html` | File | 1 | Web application entry page |
| `LICENSE` | File | 1 | License terms |
| `README.md` | File | 1 | Project documentation |
| `style.css` | File | 1 | Stylesheet |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Local preview** | `python3 -m http.server 8000` |
