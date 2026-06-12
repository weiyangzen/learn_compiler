# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/core907d.c

## Purpose
This file defines 907d display core support, mainly changing capability notifier layout and selecting 907d head/output/CRC function tables.

## Important APIs/Data Structures
- `core907d_caps_init()` waits for the NV907D capability notifier field `CAPABILITIES_4`.
- `core907d` uses common 507d init/update/notifier helpers, `head907d`, debugfs `crc907d`, and 907d DAC/SOR output functions.
- `core907d_new()` constructs the core through `core507d_new_()`.

## Control Flow
Capability initialization clears the 907d-specific done bit, requests caps using the shared 507d method, and polls until the 907d notifier marks completion. Core init and update otherwise follow the 507d path.

## Dependencies
It depends on NV907D notifier definitions, NVIF push/timer helpers, nouveau BO macros, `head.h`, `core.h`, and optional CRC symbols when debugfs is enabled.

## Integration Points
`nv50_core_new()` selects this implementation for GF110 class display cores. The function table connects later atomic commits to 907d head, DAC, SOR, and CRC logic.

## Risks
The shared caps request method must be compatible with the 907d notifier layout. Debugfs CRC pointer availability must match Kbuild's conditional CRC object inclusion.

## Test/Build Signals
Signals include no core capability timeout, working GF110 modesets through `head907d`, and functional CRC source setup when debugfs is enabled.
