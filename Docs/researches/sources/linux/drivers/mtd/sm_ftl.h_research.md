# Research: sources/linux/drivers/mtd/sm_ftl.h

## Purpose
`sm_ftl.h` defines the private data structures and debug helpers used by the SmartMedia/xD FTL implementation in `sm_ftl.c`.

## Important APIs/Data Structures
- `struct ftl_zone` stores lazy initialization state, the LBA-to-physical-block table, and a FIFO of free sectors/blocks.
- `struct sm_ftl` stores blktrans linkage, synchronization, media geometry, CIS location and buffer, cache state, timer/work item, disk geometry, and sysfs attributes.
- `struct chs_entry` maps media size to legacy cylinder/head/sector geometry.
- `SM_FTL_PARTN_BITS` defines the blktrans partition minor split.
- `sm_printk`, `dbg`, and `dbg_verbose` provide warning/debug logging controlled by the `debug` module parameter in the C file.

## Control Flow
The header has no standalone runtime flow. It shapes how `sm_ftl.c` allocates, initializes, caches, and tears down per-device state.

## Dependencies
It includes MTD blktrans, kfifo, scheduler/completion headers, and MTD core declarations. It also forward-declares internal helpers implemented in `sm_ftl.c`, including erase, bad-block marking, and media recheck.

## Integration Points
`sm_ftl.c` includes this header to share the FTL state layout across all helper functions. The embedded `struct mtd_blktrans_dev *trans` is the connection from FTL internals back to the generic MTD block translation layer.

## Risks
Several fields encode assumptions used throughout `sm_ftl.c`, including zone size, maximum LBA, block size, and cache bitmap width. Changes to this header can affect on-media mapping behavior and delayed-write correctness. The debug macros depend on a `debug` variable in the including C file, making the header tightly coupled to `sm_ftl.c`.

## Test/Build Signals
Build coverage should compile `sm_ftl.c` after any structure changes. Functional signals include correct geometry reporting, stable cache flush behavior, successful zone initialization, and no regressions in sysfs attribute creation/removal.
