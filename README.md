# TaskFlow

A task manager built as a single-page application (SPA) in plain HTML, CSS and JavaScript, with no frameworks, no build step and no server. It demonstrates **state management**, **client-side routing** and **forms**, plus registration, login and logout.

**Live demo:** https://vvvipxray-byte.github.io/taskflow/

## Run it

- Open the live demo above, or
- Download `index.html` and double-click it. It works offline because everything is in that one file.
- In VS Code, press **F5** and pick *Open TaskFlow in Chrome (offline)*.

On first visit you'll be asked to create an account. Tick *Add a few sample tasks* to explore with example data.

## Features

- **Accounts:** register, log in ("keep me logged in for 30 days"), log out, change password, delete account. Each account has its own tasks and settings.
- **Dashboard:** summary cards, an "Up next" list, a progress ring and a priority breakdown.
- **Tasks:** search, filters (active, due today, overdue, completed), sorting, tags, subtasks, and undo for deletes.
- **Settings:** profile, light/dark/system theme, accent colours, JSON export/import, and keyboard shortcuts (N, /, D, T, S).

## How the SPA concepts are implemented

All code is in `index.html`, split into labelled `<script>` sections:

| Section | What it shows |
|---|---|
| `store.js` | **State management.** A Redux-style store: one state object, changed only by dispatching actions to a pure reducer. Views subscribe and re-render, and each user's data is saved to `localStorage`. |
| `router.js` | **Routing.** A hash router with `:id` parameters, query strings, a 404 page, an auth guard that redirects to `/login?next=…`, and leave guards that warn about unsaved changes. |
| `forms.js` | **Forms.** Declarative validation rules, errors shown after a field changes or on submit, cross-field checks (confirm password), dirty tracking, and a tag input. |
| `auth.js` | **Authentication.** Passwords are salted and hashed with PBKDF2-SHA-256 (100,000 rounds) and never stored as plain text. Sessions use `localStorage` or `sessionStorage`, and repeated failed logins trigger a lockout. |
| `app.js` | The views (pages) and how they connect the store, router and forms. |

## Limitations

There is no backend, so accounts and tasks are stored in the browser that created them. They don't sync between devices or browsers, and anyone with access to that browser profile can read the stored data (passwords stay hashed). A real multi-user product would check logins on a server.
