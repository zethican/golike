# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

**Mini Roguelike** is a terminal-based roguelike dungeon crawler written in Go. It uses the [Bubble Tea](https://github.com/charmbracelet/bubbletea) TUI framework for rendering and input handling. The entire game lives in a single `main.go` file (~1,170 lines).

## Build and Run

```bash
# Build
go build -o roguelike main.go

# Run
./roguelike

# Build and run in one step
go run main.go
```

**Requirements:** Go 1.23.3+ and a terminal with color support (minimum 125x16 characters).

## Project Structure

```
golike/
├── main.go          # Entire game source (single-file architecture)
├── go.mod           # Module: tui-roguelike, Go 1.23.3
├── go.sum           # Dependency checksums
├── README.md        # Player-facing documentation
├── CLAUDE.md        # This file
└── .gitignore       # Ignores save files, internal/, logdog/
```

There are no subdirectories, packages, tests, CI/CD, or linting configuration.

## Dependencies

| Package | Purpose |
|---------|---------|
| `github.com/charmbracelet/bubbletea` | TUI framework (Elm architecture) |
| `github.com/charmbracelet/lipgloss` | Terminal styling and layout |
| `github.com/charmbracelet/bubbles` | Key binding helpers |

## Architecture

The codebase follows the **Bubble Tea Elm architecture** (`Init` / `Update` / `View` cycle) with all game logic as methods on the `Model` struct.

### Key Types

- **`Model`** — Bubble Tea model; holds `GameState`, RNG, terminal dimensions, and UI state.
- **`GameState`** — Serializable game state: player, enemies, items, dungeon map, visibility, messages.
- **`Entity`** — Shared struct for player and enemies (HP, attack, defense, position, inventory).
- **`Item`** — Game items with name, type, value, and effect.
- **`Room`** — Dungeon room rectangle (x, y, width, height).
- **`Position`** — Simple X/Y coordinate pair.

### Code Organization (within main.go)

The file is organized in this order:

1. **Constants** (lines 19-37) — Map dimensions, sight radius, tile characters
2. **Styles** (lines 40-88) — Lipgloss style definitions for UI elements
3. **Type definitions** (lines 90-151) — All struct types
4. **Key bindings** (lines 154-166) — Input mapping
5. **Game initialization** (`initialModel`, `newGame`) — Setup logic
6. **Dungeon generation** (`generateDungeon`, `generateRooms`, `carveRoom`, `createCorridor`) — Procedural level creation
7. **Entity placement** (`placeEnemies`, `placeTreasure`) — Populating rooms
8. **Visibility** (`updateVisibility`, `hasLineOfSight`) — Fog of war with Bresenham's line algorithm
9. **Player actions** (`movePlayer`, `attackEnemy`, `levelUp`, `pickupTreasure`) — Core gameplay
10. **Enemy AI** (`enemyTurn`, `enemyAttackPlayer`) — Chase-and-attack within 6-tile radius
11. **Messaging** (`addMessage`, `colorizeMessage`) — Log with word-wrap and color coding
12. **Save/Load** (`saveGame`, `loadGame`) — JSON serialization to `roguelike_save.json`
13. **Utility functions** (`min`, `max`, `abs`)
14. **Bubble Tea interface** (`Init`, `Update`, `View`) — TUI lifecycle
15. **`main()`** — Entry point

### Game Loop Flow

1. Player presses a key → `Update()` dispatches to `movePlayer()` or `attackEnemy()`
2. Player action resolves (movement, combat, item pickup, floor transition)
3. `updateVisibility()` recalculates fog of war
4. `enemyTurn()` runs AI for all living enemies
5. `View()` renders the 3-column layout (map | messages | stats)

### UI Layout

Three-column layout joined horizontally:
- **Left** (35 chars): Dungeon map with fog of war
- **Middle** (45 chars): Scrolling message log (last 10 messages)
- **Right** (25 chars): Inventory and stats panel

## Code Conventions

- **Naming:** Go standard — `camelCase` for unexported, `PascalCase` for exported. Constants use `UPPER_SNAKE_CASE`.
- **All methods** are on `*Model` (pointer receiver) except the Bubble Tea interface methods (`Init`, `Update`, `View`) which use value receivers per framework convention.
- **No packages/interfaces** — Everything is in `package main` with concrete types.
- **JSON tags** on structs enable save/load serialization.
- **Styles** are defined as package-level `var` blocks using lipgloss.

## Game Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `MAP_WIDTH` | 35 | Dungeon grid width |
| `MAP_HEIGHT` | 12 | Dungeon grid height |
| `SIGHT_RADIUS` | 5 | Player visibility radius |
| `SAVE_FILE` | `roguelike_save.json` | Save file path |

## Common Modification Patterns

### Adding a new enemy type
1. Add a new tile constant (e.g., `DRAGON = 'D'`)
2. Add spawning logic in `placeEnemies()` with stat variations
3. Add color keyword in `colorizeMessage()` for the enemy name
4. Optionally add unique AI behavior in `enemyTurn()`

### Adding a new item type
1. Add the item definition in `placeTreasure()` items slice
2. Add a new `case` in `pickupTreasure()` switch on `item.Effect`
3. Add color keywords in `colorizeMessage()`

### Adding a new stat or mechanic
1. Add the field to `Entity` struct (with `json` tag for save compatibility)
2. Initialize it in `newGame()` player setup
3. Wire it into relevant combat/action functions
4. Display it in `View()` stats panel

### Modifying the UI
- Map rendering is in `View()` starting around line 970
- Message panel, sidebar, and command bar are built in `View()` using lipgloss
- Styles are defined at the top of the file as package-level vars

## Known Limitations

- No automated tests exist
- No linter or formatter configuration (standard `gofmt` applies)
- No CI/CD pipeline
- Single-file architecture may become unwieldy as features grow
- Custom `min`/`max`/`abs` functions duplicate Go 1.21+ builtins
- The `roguelike_save.json` file is gitignored

## Development Tips

- Run `gofmt -w main.go` to format before committing
- Run `go vet ./...` to check for common issues
- The game requires a terminal of at least 125x16; test in a sufficiently large terminal
- Save files are JSON — inspect `roguelike_save.json` to debug game state
