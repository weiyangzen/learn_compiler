# Research: sources/linux/sound/pci/au88x0/au88x0_game.c

## Purpose
`au88x0_game.c` implements optional Linux gameport support for AU88x0 devices. It exposes raw and cooked joystick access through the kernel gameport subsystem using Vortex legacy and axis MMIO registers.

## Important APIs/Data Structures
The file defines `vortex_game_read`, `vortex_game_trigger`, `vortex_game_cooked_read`, `vortex_game_open`, `vortex_gameport_register`, and `vortex_gameport_unregister`. The `gameport` object stores `vortex_t` as port data, sets callbacks, and uses `gp->fuzz = 64`.

## Control Flow
If `CONFIG_GAMEPORT` is reachable, registration allocates a gameport, names it `AU88x0 Gameport`, binds it to the PCI device, installs read/trigger/cooked/open callbacks, and registers it. Raw reads return `VORTEX_GAME_LEGACY`, triggers write `0xff`, and cooked reads gather four axis registers plus inverted button bits. `vortex_game_open` toggles `CTRL2_GAME_ADCMODE` for cooked versus raw mode. If gameport support is unavailable, inline stubs return `-ENOSYS` or do nothing.

## Dependencies
The file depends on `au88x0.h`, Linux gameport APIs, delay support, and Vortex register macros such as `VORTEX_GAME_LEGACY`, `VORTEX_GAME_AXIS`, `AXIS_SIZE`, `AXIS_RANGE`, and `CTRL2_GAME_ADCMODE`.

## Integration Points
The parent driver calls `vortex_gameport_register` and `vortex_gameport_unregister` during card setup and teardown. The stored `vortex->gameport` pointer tracks ownership for unregister.

## Risks
The cooked read path treats `AXIS_RANGE` as no axis and returns `-1`, so wrong register definitions can misreport joystick movement. Mode switching sleeps 20 ms for ADC stabilization. Optional build stubs mean callers must tolerate `-ENOSYS`.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_GAMEPORT`. Runtime signals include a registered `/sys` gameport device, successful raw/cooked reads, correct button inversion, and clean unregister without leaving `vortex->gameport` dangling.
