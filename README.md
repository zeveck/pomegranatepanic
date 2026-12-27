# Pomegranate Panic

A mobile-first HTML5 game where you place ramps to keep a rolling pomegranate from falling off the screen.

**[Play it now!](https://pomegranatepanic.synapticnoise.com/)**

![Pomegranate Panic gameplay](screenshot.png)

## How to Play

1. Tap/click to place ramps and catch the rolling pomegranate
2. Big drops trigger bounces for bonus points - chain them for combos!
3. Survive as long as possible as speed increases

Found a bug? Press Ctrl+Shift+F, hold Create on a controller for a second, or pick 'Report a bug'.

## Features

- Mobile-first touch controls with drag-to-place and ghost preview
- Random ramp generation (angle and length vary like Tetris pieces)
- Bounce and combo system for bonus points
- Increasing speed over time

## Running the Game

Simply open `index.html` in a web browser, or serve it locally:

```bash
npx http-server -p 8080
```

Then visit `http://localhost:8080`

## Controls

- **Mobile**: Drag to position, release to place. Tap to restart.
- **Desktop**: Click to place. Click to restart.
- **Controller**: Plug one in and press any button (best in Chrome or Edge).

  | Action | PlayStation | Xbox | Nintendo |
  |---|---|---|---|
  | Aim the ramp (the stick's position is the ramp's position on the screen) | Left or right stick, d-pad | Left or right stick, d-pad | Left or right stick, d-pad |
  | Place it | ✕ (or □, L1, R1, L2, R2) | A (or X, LB, RB, LT, RT) | B (or Y, L, R, ZL, ZR) |
  | Pause and carry on | Options | Menu | + |
  | Title and game over screens | Left stick or d-pad, then ✕ | Left stick or d-pad, then A | Left stick or d-pad, then B |
  | Close the bug report form | ○ | B | A |

- **Report a bug**: Ctrl+Shift+F, or the 'Report a bug' button on the title and game over screens.

## Tech Stack

- Single HTML file with embedded CSS and JavaScript
- Canvas API for rendering
- No external dependencies

## Version

v0.5.1
