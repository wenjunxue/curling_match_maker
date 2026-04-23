# Curling Match Maker 

A browser-based tool for managing a recreational curling league. Balances pickup teams by Elo rating, tracks game history, and updates player rankings after each session.

## Features

- **Team balancing** — generates fair teams from the night's players using Elo ratings, with support for 2v2, 3v3, 3v4, and 4v4 matchups
- **Elo rating system** — ratings update automatically after each game; skips receive a weighted share of the Elo change
- **Teammate & enemy preferences** — optionally pair players together or keep them apart when generating teams
- **Record past games** — manually enter teams and results for a previous date, with player search to quickly find names
- **Roster management** — import/export via CSV, add players, edit skip status and preferences inline
- **History** — chronological game log with per-player Elo deltas
- **Leaderboard** — ranks players by Elo (minimum 5 games to qualify)

## Usage

Open `curling.html` directly in a browser — no server or installation needed.

1. **Import your roster** — click "Import CSV" and load your roster file
2. **Build tonight's lineup** — click or drag players from the full roster into "Tonight's Players"
3. **Generate teams** — click "Generate Teams" to get balanced matchups
4. **Record the result** — click "Record Result", mark the winning team, and save
5. **Export** — click "Export CSV" to save the updated roster with new Elo ratings

To record a game from a previous session, go to the **History** tab and click **+ Record Past Game**.

## Roster CSV Format

The CSV should include these columns:

|    Column      | Description                            |
|----------------|----------------------------------------|
| `Full Name`    | Player's full name (required)          |
| `Email`        | Optional                               |
| `Skip?`        | `Y` if the player can skip             |
| `Teammate?`    | Preferred teammate's full name         |
| `Enemy?`       | Player to avoid teaming with (private) |
| `Games Played` | Total games                            |
| `Wins`         | Total wins                             |
| `Win Rate`     | Calculated automatically               |
| `Elo`          | Current rating (default 1000)          |

Date columns (e.g. `4/7/2026`) are appended automatically when results are recorded — `3` = win, `1` = loss.
