# Research: sources/linux/drivers/mtd/chips/map_absent.c

## Purpose
This file implements a placeholder MTD chip driver named `"map_absent"`. It lets systems with socketed or removable map devices register an MTD node even when real probing fails, while all operations report that no device is present.

## Important APIs and Data Structures
- Registered driver: `map_absent_chipdrv`.
- Probe: `map_absent_probe`.
- MTD callbacks: `map_absent_read`, `map_absent_write`, `map_absent_erase`, `map_absent_sync`, and `map_absent_destroy`.

## Control Flow
When probed, the driver allocates `mtd_info`, stores the map, sets type `MTD_ABSENT`, copies the map name and size, installs operation callbacks, sets flags to zero, and uses `PAGE_SIZE` as a nominal erase size. Read, write, and erase callbacks immediately return `-ENODEV`; sync and destroy are no-ops.

## Dependencies
The file depends on MTD map/chip registration infrastructure and normal kernel allocation/module APIs.

## Integration Points
Map drivers can try a real probe such as CFI first, then call `do_map_probe("map_absent", map)` as a fallback. This preserves expected MTD numbering or device nodes while making open/use fail through MTD operation errors.

## Risks
The placeholder can hide a real probe failure if consumers only check device registration. Since operations always fail, any user must handle `-ENODEV`. The driver takes a module reference in probe and relies on `map_destroy` for release.

## Test and Build Signals
Build signal is module registration of `"map_absent"`. Runtime checks include successful fallback registration, MTD type `MTD_ABSENT`, operation failures with `-ENODEV`, and clean unregister/destroy behavior.
