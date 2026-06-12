# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/corec37d.c

## Purpose
This file implements GV100 c37d display core behavior for the newer window-based display architecture. It programs window ownership and usage bounds, uses c37d notifier formats, maps display capabilities, and emits update/interlock methods.

## Important APIs/Data Structures
- `corec37d_wndw_owner()` assigns eight windows to heads.
- `corec37d_update()` emits cursor and window interlock flags plus the c37d update method.
- `corec37d_ntfy_init()` and `corec37d_ntfy_wait_done()` manage the newer generic display notifier layout.
- `corec37d_caps_init()` constructs and maps the display capabilities object.
- `corec37d_init()` binds notifier DMA and programs per-window format/usage bounds.
- `corec37d` selects `headc37d`, `sorc37d`, and optional `crcc37d`.

## Control Flow
Initialization emits notifier context setup and window format/usage bounds, then marks `assign_windows` true. During commit, update optionally enables notification, emits cursor/window interlocks, sends the update method, and disables notification. Window ownership can be programmed separately through the function-table callback.

## Dependencies
It depends on c37b push helpers, C37D class definitions, NVIF class/timer helpers, nouveau BO notifier macros, and head/SOR/CRC function tables.

## Integration Points
`nv50_core_new()` selects this implementation for GV100. It is the base for later c57d behavior and supplies shared notifier, caps, update, and ownership helpers reused by newer core files.

## Risks
The implementation hard-codes eight windows. Usage bounds disable upscaling and set specific input LUT/scaler capabilities, which affects plane validation and assignment. Capability mapping errors are fatal for init.

## Test/Build Signals
Signals include successful caps object construction/mapping, correct ownership of eight windows, working interlock updates for cursor/window commits, and debugfs CRC capture through `crcc37d` when enabled.
