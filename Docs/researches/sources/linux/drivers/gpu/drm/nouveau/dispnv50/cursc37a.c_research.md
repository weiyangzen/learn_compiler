# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/cursc37a.c

## Purpose
This file implements c37a-class cursor immediate methods for the newer display architecture while reusing the shared 507a cursor plane construction and validation.

## Important APIs/Data Structures
- `cursc37a_point()` emits NVC37A `SET_CURSOR_HOT_SPOT_POINT_OUT(0)`.
- `cursc37a_update()` emits the NVC37A update method.
- `cursc37a` is the immediate-channel function table.
- `cursc37a_new()` calls `curs507a_new_()` with c37a methods and per-head interlock bit encoding.

## Control Flow
The generic cursor plane code validates and prepares cursor state as in 507a. Commit-time immediate operations call the c37a point and update methods, using `nvif_chan_wait()` before writing the mapped object.

## Dependencies
It depends on `curs.h`, `atom.h`, and NVC37A method definitions.

## Integration Points
`nv50_curs_new()` selects this for GV100 and newer cursor classes. The object integrates with the newer core update path that uses cursor interlock flags.

## Risks
Only method emission differs from 507a; validation and construction assumptions are inherited. If newer hardware supports additional cursor formats or dimensions, this file does not advertise them by itself.

## Test/Build Signals
Signals include working cursor movement on c37a-class hardware, correct per-head interlock bits, and no immediate-channel wait warnings under cursor movement load.
