# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

# Project Overview
This is a **Wails 3** application named "Lemon", combining a **Go** backend with a **Vue 3** frontend.

- **Backend**: Go 1.24+ using `github.com/wailsapp/wails/v3`
- **Frontend**: Vue 3, Vite, Tailwind CSS
- **Build Tool**: `wails3` CLI, wrapped by `Taskfile.yml`

# Common Commands

## Development
Start the application in development mode with hot-reloading for both Go and frontend changes:
```bash
wails3 dev
# OR
task dev
```
This command will:
1. Build the frontend (Vite).
2. Compile the Go backend.
3. Launch the application window.

## Build
Build the application for production:
```bash
wails3 build
# OR
task build
```
The output binary will be placed in the `bin/` directory.

## Run
Run the built binary:
```bash
task run
```

## Frontend-only
To work on the frontend independently (e.g., for installing dependencies):
```bash
cd frontend
npm install
npm run dev
```

# Architecture

## Backend (Go)
- **Entry Point**: `main.go` initializes the Wails application using `application.New()`.
- **Services**: Backend logic is exposed to the frontend via **Services**. See `GreetService` in `greetservice.go`.
    - Services are registered in `main.go` via `application.NewService(&GreetService{})`.
- **Events**: The backend can emit events to the frontend (e.g., the "time" event in `main.go`).
- **Assets**: Frontend assets are embedded into the Go binary using `//go:embed all:frontend/dist`.

## Frontend (Vue + Tailwind)
- **Source**: Located in `frontend/src`.
- **Configuration**:
    - `frontend/vite.config.js`: Vite build configuration.
    - `frontend/tailwind.config.js` (or implicit in v4): Tailwind CSS configuration.
- **Bindings**: Wails automatically generates bindings for Go services. Check `frontend/bindings` (if generated) or Wails runtime usage.

## Interop
- **Go -> JS**:
    - Events: `app.Event.Emit("eventName", data)`
- **JS -> Go**:
    - Service calls: Methods on `GreetService` are callable from the frontend.
