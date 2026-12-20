# makefun-flight-game-20261220

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/wuminzhe36-arch/makefun-flight-game-20261220/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/wuminzhe36-arch/makefun-flight-game-20261220/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

SKYBOUND — Ring Runner: an original offline flight game. Thread 10 glowing rings over a valley, then land on the runway before time runs out.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 — or open `game/index.html` directly in a desktop browser. No network, no external assets.

---

# SKYBOUND — Ring Runner

An original, fully offline flight game in a single static HTML file.
Chase view over a green valley with mountains, a winding river, villages,
and a lit runway. Thread all 10 glowing rings, then land before time runs out.

## Run it

Option A — just open the game:

```
game/index.html
```

in any desktop browser. No server, no network, no external assets.

Option B — build `out/` with Node 22+:

```
MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

## Controls

| Input | Action |
|---|---|
| ↑ / W, ↓ / S | Pitch up / down |
| ← / A, → / D | Bank left / right (turns the aircraft) |
| Mouse move | Steer (pitch + bank); toggle with `M` |
| Shift / `+` | Increase throttle |
| Ctrl / `-` | Decrease throttle |
| Space | Boost |
| G | Landing gear |
| P | Pause |
| R | Restart |
| Enter / click | Start |

## Objective & scoring

- Fly through the active gold ring: **+100 points, +8 seconds**.
- Clear all 10 rings, then land on the runway: **+500** plus a time bonus.
- Watch the HUD: altitude and speed tapes, compass strip, attitude
  indicator, lit gauges, throttle bar, and terrain/stall warnings.
- Touching the ground off-runway, too fast, or misaligned ends the flight.

## Demo scenes

Deterministic views for screenshots (physics frozen, real game render):

- `game/index.html?scene=1` — title / start view
- `game/index.html?scene=2` — flying toward the rings
- `game/index.html?scene=3` — banking turn
- `game/index.html?scene=4` — runway approach, gear down

Add `&play=1` to unfreeze a scene and fly from it.

## Tech

Real-time 3D with Three.js vendored locally at `game/vendor/three.min.js`
(MIT): procedural terrain, sky, aircraft and runway, all textures generated
in code, zero external requests at runtime. `main.ts` uses only
`node:fs`/`node:path`/`node:url`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=dcsr69pc&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
