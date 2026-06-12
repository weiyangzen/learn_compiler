# Research: sources/linux/block/partitions/core.c

## Purpose
This file is the block partition-management core. It selects a partition-table parser, allocates scan state, creates and destroys partition `block_device` instances, publishes partition sysfs attributes and uevents, and coordinates rescans when a disk's media or capacity changes.

## Important APIs/Data Structures
- `check_part[]` is the ordered parser table; probe order is a compatibility policy because several legacy formats can overlap or masquerade as one another.
- `allocate_partitions()`, `check_partition()`, and `free_partitions()` own the temporary `parsed_partitions` scan state.
- `add_partition()`, `drop_partition()`, `bdev_add_partition()`, `bdev_del_partition()`, and `bdev_resize_partition()` manage persistent partition devices in `disk->part_tbl`.
- `blk_add_partitions()` and `bdev_disk_changed()` implement full rescan behavior.
- `part_type` and its sysfs attributes expose per-partition data such as number, start, size, read-only state, alignment, stats, and optional metadata-based uevents.

## Control Flow
- `check_partition()` allocates scan state, initializes the log buffer, and runs parsers from `check_part[]` until one reports success; I/O errors are remembered and reported only if no parser succeeds.
- `blk_add_partitions()` calls `check_partition()`, handles beyond-end-of-disk conditions, sends a disk `KOBJ_CHANGE` event, and iterates through discovered slots to create partitions with `blk_add_partition()`.
- `add_partition()` allocates a `block_device`, chooses a device number, publishes the partition device and `holders` directory, and inserts it into the disk xarray.
- `bdev_disk_changed()` tears down all existing partitions, invalidates cached data, optionally zeroes capacity for removable behavior, and triggers a fresh scan.
- Manual partition add/delete/resize helpers run under `disk->open_mutex` and enforce liveness, overlap, and open-count constraints.

## Dependencies
- Depends on `check.h` plus many block-core exports from `genhd.c`, `bdev.c`, and statistics helpers.
- Uses sysfs, the device model, xarray, vmalloc, RAID autodetect hooks, and page-cache sector reading.

## Integration Points
- Central integration hub for all partition format parsers listed in `check.h`.
- Consumed by `genhd.c` during initial add-disk partition scan and by `ioctl.c` for manual `BLKPG` updates.
- Supplies partition uevents and metadata used by userspace naming and auto-assembly tools.

## Risks
- Probe ordering is policy-sensitive: reordering `check_part[]` can change which parser claims ambiguous media.
- Device-number allocation, holder-directory creation, and xarray insertion must stay consistent through failure paths or orphaned partition devices can appear.
- Rescan logic intentionally retries when native capacity unlocking changes visible size, which makes state transitions subtle.

## Test/Build Signals
- Strong runtime tests include add-disk scans for multiple formats, manual add/delete/resize ioctls, overlapping partition rejection, rescan-after-capacity-change, metadata uevents, and teardown of open or held partitions.
- Build signals depend on the parser symbol matrix and on `part_type` attribute helpers from the surrounding block core.
