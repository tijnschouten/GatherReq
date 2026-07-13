# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**GatherReq** is a World of Warcraft TBC Classic (`2.5.6`, interface `20506`) addon. There is no build system, no test suite, and no linter. The addon is two Lua files loaded in order by the `.toc`:

1. `Data.lua` — all data tables (node names → required skill, aliases, reference item IDs, lockpickable doors)
2. `Core.lua` — all logic (tooltip hooking, reference frame UI, notifications, skill tracking)

## Development workflow

There are no CLI commands. Development cycle:

1. Edit `Data.lua` or `Core.lua`
2. Copy the three files (`GatherReq.toc`, `Data.lua`, `Core.lua`) plus `assets/` into the WoW addons folder: `World of Warcraft/_tbc_/Interface/AddOns/GatherReq/`
3. In-game: `/reload` to apply changes, then test the tooltip or `/gatherreq`

CurseForge packaging uses `.pkgmeta` (BigWigs packager format). The `dist/` folder contains pre-built zips; do not edit files there.

## Architecture

### Namespace

Both files share an addon-local table `PST` (passed as the second vararg). `Data.lua` populates `PST.Data.*`; `Core.lua` reads from it. `_G[addonName]` is also set so other addons can introspect.

### Tooltip matching pipeline (`Core.lua: GetTooltipMatches`)

1. **Item match** — `tooltip:GetItem()` checked against `Data.Lockboxes` (exact item name)
2. **Unit/skinning match** — `tooltip:GetUnit()` → `GetSkinningRequirement()` derives skill from mob level formula
3. **Line scan** — every tooltip line is stripped of color codes and decorations (`NormalizeTooltipText`), then:
   - Exact match via `ResolveTextMatch` (checks MiningNodes → MiningAliases → HerbNodes → LockedObjects → LockpickableDoors)
   - Substring scan via `CollectContainedTextMatches` (handles minimap tooltips like "Rich Thorium Vein (2)")

`MiningAliases` covers shortened minimap node names (e.g. `"Copper"` → `"Copper Vein"`).

### Skill coloring

`GetLineColor(currentSkill, requiredSkill)` → profession-difficulty colors:
- Red: unlearned or below requirement
- Orange: 0–24 above requirement
- Yellow: 25–49 above
- Green: 50–98 above
- Gray: 99+ above (trivial)

### Skill notifications (`RefreshTrackedSkills`)

Fired on `SKILL_LINES_CHANGED` and `PLAYER_LEVEL_UP`. Compares current skill against `self.trackedSkills` snapshot. If skill increased, calls `GetUnlockedEntries` to find newly accessible nodes/boxes and shows a chat + raid-warning toast via `Notify`. Also fires when a training rank becomes available.

### Reference frame

`/gatherreq [mining|herbs|lockpicking|skinning]` or `/gr`. Built lazily by `CreateReferenceFrame()`, stored in `PST.referenceFrame`. Registered in `UISpecialFrames` so `Esc` closes it. Auto-hides on `PLAYER_REGEN_DISABLED` (combat). Rows are pre-allocated up to `REFERENCE_MAX_ROWS = 40` and shown/hidden per category.

## Data conventions

- **MiningNodes / HerbNodes**: `{ ["Node Name"] = requiredSkill }` — integer skill
- **MiningAliases**: short minimap name → full node name (for nodes whose minimap title is trimmed)
- **Lockboxes / LockedObjects**: `{ ["Object Name"] = requiredSkill }` — integer skill
- **LockpickableDoors**: `{ ["Door Name"] = { skill = N, location = "Zone" } }`
- **\*ReferenceItems**: `{ ["Node/Box Name"] = itemId }` — used so the reference frame icon hovers show the real item tooltip (including auction addon prices)
- **TrainingRanks**: `{ ["Profession"] = { [maxSkillCap] = { rank, skill, level } } }` — keyed by the *current cap* (75/150/225/300)

## Important constraints

- English-only; tooltip matching is by English string.
- No saved variables — no `SavedVariables` in the `.toc` and no persistence across sessions.
- The addon only hooks `GameTooltip`; it does not create its own tooltip frame.
- `tooltip.__PSTAddingLine` is a reentrancy guard — `ProcessTooltip` sets it before calling `tooltip:AddLine` (which fires `OnShow` again) and clears it after.
