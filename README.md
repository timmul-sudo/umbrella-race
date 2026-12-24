# Umbrella Duel

A one-player browser game. Two men stand on a wet square at night, each with a folding umbrella held under one leg. The first to get his open wins.

## How to play

1. Wait for **Pump!** Tapping early costs you time at the start.
2. Tap **Pump** fast to charge the spring. It leaks if you slow down.
3. When **Open** lights up, hit it before the computer does. Pressing it too soon jams the umbrella.

First to three rounds wins. On a keyboard, Space pumps and Enter opens.

## Run it

Everything is in `index.html`, with no build step. Open it in a browser, or host it with GitHub Pages.

## Change the difficulty

Near the top of the script in `index.html`:

- `LV`: the four rivals. `secs` is roughly how long each takes to charge, `react` is his delay before pressing Open, and `rain` is how hard it rains.
- `PER_TAP` and `LEAK`: how much each tap adds, and how much drains per second.
- `WINS`: rounds needed to win.
