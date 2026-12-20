# Cliprr

Cliprr is a media analysis and download tool with a React client and a Node.js server, built end to end. Paste a media link, inspect what the server finds, and download the result.

## Features

- React client for submitting media links and viewing results
- Express server that analyses submitted media and prepares downloads
- Unique job identifiers with UUID
- Separate client and server packages that run independently

## Tech stack

- Frontend: React (in `client/`)
- Backend: Node.js, Express (in `server/`)

## How it works

The client sends a media URL to the Express server. The server analyses the link, prepares the downloadable file, and returns it to the client for saving.

## Getting started

Server:

```bash
cd server
npm install
npm run dev
```

Client:

```bash
cd client
npm install
npm run dev
```
