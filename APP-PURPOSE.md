# dbgate-fork — Repository Purpose

## Core Purpose
`dbgate-fork` is a first-party fork of the open-source **DbGate** database client and manager. It provides a cross-platform UI (Electron, web, Docker) for browsing, editing and administrating a wide range of relational and NoSQL databases. The fork adds internal tooling, custom scripts and packaging required for the weretradeIT ecosystem, but the core application remains a general purpose database manager.

## Scope — What This Repo Owns
- **Application code** (`app/`, `(web UI source lives in packages/web)`, `(Electron source lives in packages/electron)`): UI components, routing, state management.
- **Backend server** (`(source lives in packages/)`): Node/Express API exposing CRUD, schema compare, query execution, scripting.
- **Plugin architecture**: Mechanism for community-provided extensions (CSV import, chart visualisation, AI chat).
- **Docker image** (`docker/` & `docker-compose.yaml`): Containers for web version and API.
- **Build & dev tooling** (`(scripts live in packages/scripts)`, `yarn` commands, `workspaces` config) that automate packaging and plugin handling.
- **Documentation** (`README.md`, `(docs live in packages/docs)`): User guides, feature list.
- **Testing suite** (`e2e-tests/`, `integration-tests/`): End-to-end and integration tests for core features.

## Explicit Non-Goals
- It does **not** provide any proprietary database drivers; all drivers are external npm packages.
- It does not host any production data or act as a database service itself.
- The repo does not manage user authentication beyond local Electron login; authentication is delegated to the host environment.
- No AI-driven features are added here; those belong in separate weretradeIT services.

## Integrations and Data Flow
- **Database connectors**: Individual drivers (MySQL, PostgreSQL, MongoDB, etc.) are loaded at runtime based on user-provided connection strings.
- **Plugin ecosystem**: Plugins are normal npm packages installed into the workspace; the core loads them dynamically.
- **Docker**: `docker-compose` ties the API container to a configurable database host; UI connects via `http://localhost:3000`.
- **CLI scripts** (`adjustPackageJson.js`, `setCurrentVersion.js`) integrate with the weretradeIT CI pipeline for version bumping and release.
- **Electron wrapper**: Packages the web UI into a desktop app using Electron, exposing local file system for import/export.

## Pre-Build Boundary Check
1. Run `yarn lint && yarn typecheck` to ensure no TypeScript regression.
2. Execute the full test matrix (`yarn test:run && yarn test:coverage`).
3. Verify Docker image builds with `docker build -t dbgate-fork .` and starts without missing env vars.
4. Ensure any new driver dependency is listed in `package.json` and has a compatible licence.
5. Confirm that plugin packaging scripts (`plugins:copydist`) succeed and the `(dist is generated)` folder contains expected assets.

## Evidence
- `/opt/data/cache/scratch/app-purpose-audit/dbgate-fork.md` (audit bundle)
- `README.md` outlining features and licensing
- `package.json` with workspace configuration and scripts
- `docker-compose.yaml` and Dockerfiles in `docker/`
- Source directories `app/`, `(source lives in packages/)`, `plugins/`
