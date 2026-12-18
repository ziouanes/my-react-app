# My React App

A React learning playground that combines a real-time multiplayer Tic-Tac-Toe game (React + Socket.IO) with a small jewelry shop demo featuring a product list, category filter and shopping cart.

## Features

- **Online Tic-Tac-Toe** (`src/appgame2.js`, the component rendered by default)
  - Game state is shared through a Socket.IO server, so every connected browser sees the same board in real time
  - Winner and draw detection, "Next player" indicator
  - "Restart Game" button that resets the board for all players
- **Local Tic-Tac-Toe** (`src/appgame.js`): the same game played on a single screen, without the server
- **Jewelry shop demo** (`src/App.js`)
  - Product list with a category filter (All, Necklaces, Bracelets, Earrings, Rings)
  - Add to cart, with quantity tracking for repeated items
  - Cart with per-item subtotals and a total price in MAD
  - Banner, care-scale rating and a footer with a newsletter form
- **Clock component** (`src/Horlog.js`) showing the current time

## Tech Stack

- React 19 (Create React App, `react-scripts` 5.0.1)
- Socket.IO client 4.8
- Node.js server with Express 4 and Socket.IO 4.8
- React Testing Library

## Project Structure

```
my-react-app/
├── public/              # Static assets and index.html
├── server/
│   └── server.js        # Express + Socket.IO game server (port 3001)
└── src/
    ├── index.js         # Entry point (chooses which component to render)
    ├── appgame2.js      # Multiplayer Tic-Tac-Toe
    ├── appgame.js       # Local Tic-Tac-Toe
    ├── App.js           # Jewelry shop demo
    ├── Horlog.js        # Clock component
    ├── components/      # Banner, Cart, Categories, ProductList, ProductItem, CareScale, Footer
    └── styles/          # Component stylesheets
```

## Getting Started

### Prerequisites

- Node.js and npm

### Run the game server

```bash
cd server
npm install
npm start
```

The server listens on port 3001.

### Run the React app

In another terminal, from the project root:

```bash
npm install
npm start
```

Open http://localhost:3000 in your browser. Open the page in two tabs or browsers to play against each other.

### Other scripts

```bash
npm test        # Run the test runner in watch mode
npm run build   # Build the app for production into the build/ folder
```

## Usage

`src/index.js` decides which component is shown. By default it renders the multiplayer game (`Appgame2`). To show the jewelry shop or the local game instead, render `<App />` or `<Appgame />` in `src/index.js`.

The Socket.IO server exposes these events:

| Event    | Direction        | Description                                    |
|----------|------------------|------------------------------------------------|
| `update` | server to client | Sends the current board and the next player    |
| `move`   | client to server | Sends the new board after a move               |
| `reset`  | client to server | Resets the game for all connected players      |
