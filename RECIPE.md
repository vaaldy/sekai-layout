# Sekai

A full-window playable 16-bit pixel-art mountain village layout for Herdr Desktop where you walk, jump, dash, swim, sit with agent NPCs, and open live agent terminals, Files, and Git changes directly from in-world portals without leaving the scene.

![Sekai](preview.png)

## What you see

- **Root (`root`, row):** Frameless window (`titlebar: "none"`, macOS traffic lights `[12, 16]`), `#131a32` background, `14, 12` terminal padding, `1px` `border`-colored divider.
- **Main world (`sekai-world`, block, `window_drag: true`, `content: { mod: "sekai", props: { role: "layout" } }`):**
  - Renders a `320×180` logical-pixel viewport scaled into the window (`960×380` world) with a day/dusk/night/dawn sky cycle, twinkling stars, parallax mountain layers, drifting mist, and flying flocks of birds.
  - **Outdoors:** dirt ground, snowy stone and timber platforms, oak trees, a 2-depth swimmable pond (`x = 190..320`) with water-tint bands and splash/bubble particles, and 3–5 ambient wildlife creatures (bunnies, frogs, chickens).
  - **Timber cottage (L1–L3) & portals:**
    - L1 (`y = 346`): `WORKSPACES` portal, `FILES` portal, `TABS / AGENTS` portal, and `COMMAND` block (`x = 800`).
    - L2 (`y = 304`): `FIREPLACE` (toggleable fire + chimney smoke), `STASH` chest, `GIT` portal, right-bay table & chairs (`707..751`) where both you and NPCs can sit, and live workspace agent NPCs strolling with nameplates and status dots.
    - L3 (`y = 262`) & balcony: workbench, bookshelf, armory, and scenic camera vista zoom (`0.73`).
  - **HUD:** top-left active workspace plaque, top-right controls hint, 9-slot hotbar (`1`–`9`), and bottom interaction prompt (`E · ...`).
- **Right side panel (`panel`, column, `hidden: true`, `368px` wide, `min: 280`, `max: 900`):**
  - `panel-body` stack containing Herdr's shipped `files` and `changes` mods, toggled by the cottage `FILES` and `GIT` portals.

## How it behaves

- **Agent NPCs & statuses (on L2 `y = 304`):**
  - Each live agent in the active workspace (`localAgents()`) spawns as an NPC with a deterministic outfit variant (`0`–`2`), nameplate, and status dot: `#f5d27a` (`working`), `#67e0d4` (`idle`), or `#8cabc9` (other).
  - NPCs gently stroll L2, occasionally sit on unoccupied right-bay chairs (`l2-chair-left`, `l2-chair-right`), and pause to face you when nearby. Pressing `E` / `Enter` opens that agent's live terminal in a centered native `dialog` overlay (`52% × 76%`) with a `× CLOSE` title bar (`role: "terminal-title"`).
- **Controls & interactions:**
  - `←`/`→` or `A`/`D`: move; `↑`/`W`/`Space`: double jump (or swim upward in the pond); `↓`/`S`: drop through one-way platforms; `X`/`Shift`: directional double dash.
  - `E` / `Enter`: activate nearest portal (`WORKSPACES`, `FILES`, `GIT`, `STASH`, `FIREPLACE`, `COMMAND`, `TABS / AGENTS`), talk to nearby agent NPC (preferred over chairs), or sit/stand on L2 chairs.
  - `F` / `Z` / `J` (or `E` away from interactables): swing equipped Summit Blade or Mason Pickaxe to pop wildlife creatures and sky birds into pixel puffs.
  - `I`: open backpack/equipment/stash modal; `1`–`9`: select hotbar slot; `T`: advance time of day; `Ctrl-E`: toggle agent picker; `Esc`: close active terminal dialog.
- **Persistence:** per-workspace player position, sitting/water state, `dayStart`, `fireplaceOn`, `lastAgentTerminal`, creatures, `killedBirds`, `agentNpcs`, and `stash` are saved synchronously via Herdr `shared()` and serialized to `~/.config/herdr-app/sekai-state-<worldId>.json`.

## Built from

- **Layout file:** `layouts/sekai.json`
- **Custom mod:** `mods/sekai/` (`main.js`, `world.js`, `world-data.js`, `player.js`, `agents.js`, `identity.js`, `inventory.js`, `creatures.js`, `npcs.js`, `persistence.js`, `mod.json`, `assets/`).
  - `props` roles handled in `main.js`: `role: "layout"` (full-window layout block), `role: "terminal-title"` (embedded terminal dialog header), `role: "agent-picker"` (modal agent picker).
- **Shipped mods referenced:** `files`, `changes` (in `panel-body` stack).
- **Host APIs & commands (`herdr`, `gpui-kit`, `fs/promises`):**
  - `herdr`: `agents()`, `checking()`, `closeOverlay()`, `focused()`, `home()`, `layout()`, `nextCommand()`, `openOverlay()`, `panes()`, `props()`, `run()`, `setShared()`, `settings()`, `shared()`, `spaces()`, `theme()`, `window()`.
  - `fs/promises`: `readFile()`, `writeFile()` for per-world state backup.
  - Commands called: `layout.hide`, `layout.select`, `layout.show`, `mod.open`, `space.new`, `space.select`, `tab.new`.

## Watch out

- **Self-contained layout mode:** when mounted with `props: { role: "layout" }`, `sekai` uses its built-in workspace picker (`choosingSpace`) and the layout's `panel-body` `changes`/`files` stack so no external dotfiles mods (`tab-prefix`, `sekai-changes`, `sekai-bridge`) are required.
- **Switching back:** `cmd-shift-l` (`layout.switch`) cycles back to `main` or other layouts at any time.
- **Swing requirement:** killing creatures and birds requires `gear.summit-blade` or `gear.mason-pick` selected on the hotbar (slot `1` by default) or equipped.
- **Click to focus:** if keyboard movement stops after interacting with an overlay or another window, click anywhere inside the Sekai viewport to re-focus `this.handle`.

## Done when

1. `herdr-app check mods/sekai` passes with no errors.
2. `herdr-app do layout.switch --name sekai` activates the layout and `herdr-app status` reports `layout: "sekai"` and `errors: []`.
3. Walking to `WORKSPACES` and pressing `E` opens the workspace switcher; walking to `FILES` or `GIT` toggles the right `panel` stack.
4. Walking onto L2 (`y = 304`) shows live workspace agent NPCs; pressing `E` near an NPC opens its live terminal in a dialog overlay, and pressing `× CLOSE` or `Esc` returns focus to Sekai.
5. Reloading or switching back to `sekai` restores player position, stash/inventory, creatures, and NPCs.
