# Research: sources/linux/include/linux/mtd/qinfo.h

## Purpose
Defines LPDDR query information structures and helper macros for LPDDR command-set probing.

## Important APIs/data structures
`struct lpddr_private` stores chip table, geometry, QINFO data, and map/private command-set state. `struct qinfo_query_info` maps query string, vendor/device IDs, buffer offset/size, hardware block count, and buffer size shifts. `struct qinfo_chip` describes manufacturer/device IDs, name, size, shift, numeraseregions, and region info. Helpers include `lpddr_build_cmd()`, `CMD()`, `CMDVAL()`, and `lpddr_cmdset()`.

Local declaration scan: 7 macros, 6 struct declarations, 0 enum declarations. Notable declarations include structs `lpddr_private`, `qinfo_chip`, `flchip`, `qinfo_query_info`, `qinfo_chip`, `mtd_info`.

## Control flow
LPDDR probing reads query info from the map, matches it against `qinfo_chip` entries, builds command words using the map bank width, and initializes an MTD command set with erase-region geometry.

## Dependencies
Includes `linux/mtd/map.h` and `linux/mtd/pfow.h`, relying on map accessors and PFOW command definitions. Direct include scan: `<linux/mtd/map.h>`, `<linux/wait.h>`, `<linux/spinlock.h>`, `<linux/delay.h>`, `<linux/mtd/mtd.h>`, `<linux/mtd/flashchip.h>`, `<linux/mtd/partitions.h>`.

## Integration points
Used by LPDDR/PFOW command-set code to bind map-based LPDDR flash into the MTD chip-driver model.

## Risks
Command word construction must replicate values across the full map bank width. Manufacturer/device wildcards can overmatch if geometry checks are weak. Query fields are persistent device ABI.

## Test/build signals
Build signals are LPDDR command-set drivers. Runtime signals include query signature detection, chip table match, command construction at the right bus width, and valid erase-region registration.
