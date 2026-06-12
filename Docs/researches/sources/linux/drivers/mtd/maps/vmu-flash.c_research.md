# Research: sources/linux/drivers/mtd/maps/vmu-flash.c

## Purpose
This file bridges Sega Dreamcast Visual Memory Unit storage on the Maple bus into MTD devices. Each VMU partition becomes a small writeable, no-erase MTD device whose reads and writes are translated into Maple memory-card block commands.

## Important APIs/Data Structures
`struct memcard` captures VMU geometry, phase counts, partition count, MTD array, and transient read buffer. `struct vmupart` holds per-partition block counts, root block, name, and `vmu_cache`. `struct mdev_part` links an MTD instance back to the Maple device and partition number. The MTD callbacks are `vmu_flash_read()`, `vmu_flash_write()`, and `vmu_flash_sync()`.

## Control Flow
`probe_maple_vmu()` installs unload/error callbacks and calls `vmu_connect()`. Connect parses Maple function data, allocates per-card arrays, starts a `MAPLE_COMMAND_GETMINFO` query, and lets `vmu_queryblocks()` recursively register each partition when geometry replies arrive. Reads map byte offsets to VMU blocks, use a one-second cache when possible, and otherwise issue phased block reads through `maple_vmu_read_block()`. Writes read-modify-write whole blocks with `maple_vmu_write_block()` and invalidate cache. Disconnect unregisters all partition MTD devices and frees card state.

## Dependencies
The driver depends on the Dreamcast Maple bus API, wait queues and `mdev->busy` conventions, MTD core registration, and kernel allocation/timing helpers.

## Integration Points
It registers a `maple_driver` for `MAPLE_FUNC_MEMCARD`. The MTD layer sees normal `mtd_info` objects, while Maple callbacks handle asynchronous device communication and file-error reporting.

## Risks
Hot unplug is difficult because MTD users may hold references; `vmu_can_unload()` blocks unload while refcounts are nonzero. Maple timeouts and interrupted waits require manual queue cleanup. The cache is short-lived and per partition but writes invalidate it only after block write attempts.

## Test/Build Signals
Build requires Maple bus and MTD support. Runtime signals include VMU geometry logs, per-partition MTD registration, successful Maple read/write commands, and clean unregister on device removal.
