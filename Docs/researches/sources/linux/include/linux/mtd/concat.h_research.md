# Research: sources/linux/include/linux/mtd/concat.h

## Purpose
`mtd/concat.h` declares APIs for concatenating multiple MTD devices into a single logical MTD device, including virtual dynamic concatenation support.

## Important APIs/Data Structures
It defines `struct mtd_concat` with embedded `mtd_info`, subdevice count, and subdevice array. APIs include `mtd_concat_create()`, `mtd_concat_destroy()`, and optional virtual concat helpers for node creation, adding items, joining, destroying joins, and cleanup.

## Control Flow
Callers create a logical MTD by passing ordered subdevices and a name. The concat layer exposes combined size/operations and dispatches accesses to the appropriate underlying MTD segment. Virtual concat support can collect devices, create joins, and tear them down dynamically.

## Dependencies
It depends on MTD core `struct mtd_info`; optional virtual concat behavior is controlled by MTD configuration symbols.

## Integration Points
Used by board/platform MTD setup and optional runtime virtual concatenation to present multiple flash chips or partitions as one device.

## Risks
Subdevice ordering and boundary calculations determine logical addresses; mistakes can route writes to the wrong chip. All subdevices must have compatible operation constraints for the joined device to behave predictably.

## Test/Build Signals
Build signals include MTD concat and virtual concat configurations. Runtime signals include creation/destruction of concatenated devices, cross-boundary read/write/erase tests, and cleanup of virtual joins/items.
