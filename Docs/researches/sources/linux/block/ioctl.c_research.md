# Research: sources/linux/block/ioctl.c

## Purpose
This file is the generic ioctl and io_uring command dispatcher for block device files. It handles common block ioctls in the core, mediates partition-table edits, device geometry queries, discard/zeroing operations, persistent reservations, zone management, crypto ioctls, and compat translations before falling back to driver-specific methods.

## Important APIs/Data Structures
- `blkdev_ioctl()` and `compat_blkdev_ioctl()` are the main entry points used by `fops.c`.
- `blkdev_common_ioctl()` centralizes commands shared between native and compat paths.
- `blkpg_do_ioctl()` implements `BLKPG_{ADD,DEL,RESIZE}_PARTITION` against `bdev_add_partition()`, `bdev_del_partition()`, and `bdev_resize_partition()`.
- The persistent reservation helpers (`blkdev_pr_*`) translate user structs into `disk->fops->pr_ops` calls.
- `struct blk_iou_cmd` and `blkdev_uring_cmd()` implement the block `io_uring` discard command path.

## Control Flow
- Native and compat entry points first peel off commands with ABI-specific payloads such as `HDIO_GETGEO`, `BLKPG`, `BLKGETSIZE`, and tracing setup variants.
- Remaining commands flow through `blkdev_common_ioctl()`, which checks permissions, write access, range alignment, and feature support before dispatching to helpers.
- Destructive range operations (`discard`, `secure erase`, `zeroout`) invalidate overlapping page cache and then issue block-layer requests.
- `BLKRRPART` triggers `disk_scan_partitions()` on whole disks only, with admin permission.
- If the core does not recognize a command, the code falls back to driver `ioctl` or `compat_ioctl`.
- The io_uring discard path validates the byte range, invalidates cached pages, allocates one or more discard BIOs, and completes through task-work after BIO end I/O.

## Dependencies
- Pulls in UAPI block ioctl definitions, block geometry structs, compatibility helpers, page-cache invalidation helpers, trace and crypto internals, and persistent-reservation interfaces from `struct block_device_operations`.
- Uses local `blk.h` and `blk-crypto-internal.h` for queue and crypto helpers.

## Integration Points
- Connects userspace tools such as `blockdev`, partition editors, tracing tools, and reservation managers to the generic block core.
- Hands partition edits to `partitions/core.c`, zone commands to zoned-device helpers, and crypto/reservation calls to driver-provided ops.
- Shares mode derivation with `fops.c` through `file_to_blk_mode()`.

## Risks
- This file mixes capability checks, compat ABI translation, cache invalidation, and driver fallbacks; mistakes can create privilege bugs or wrong-on-disk updates.
- Partition editing and range-discard operations are particularly sensitive because they change visible topology or destroy data.
- The io_uring discard path intentionally restricts multi-BIO NOWAIT behavior; relaxing that incorrectly would obscure partial-failure reporting.

## Test/Build Signals
- Strong runtime signals include `BLKGETSIZE64`, `BLKSSZGET`, read-only toggles, discard/zeroout alignment failures, partition add/delete/rescan flows, compat ioctl coverage, and reservation passthrough on capable drivers.
- Build success depends on optional `CONFIG_COMPAT` and driver op signatures remaining aligned with the helper code.
