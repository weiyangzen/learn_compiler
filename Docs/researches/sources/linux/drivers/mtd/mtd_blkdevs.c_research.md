# Research: sources/linux/drivers/mtd/mtd_blkdevs.c

## Purpose
This file is the common bridge between MTD translation drivers and the Linux block layer. It lets translation modules such as `mtdblock` register `mtd_blktrans_ops`, creates `gendisk`/blk-mq queues for each eligible MTD, and routes block requests to translation callbacks.

## Important APIs/Data Structures
`blktrans_majors` tracks registered translation drivers. `mtd_blktrans_ops` supplies callbacks such as `readsect`, `writesect`, `flush`, `discard`, `open`, `release`, `add_mtd`, and `remove_dev`. `mtd_blktrans_dev` instances own the disk, blk-mq tag set, request list, locks, open count, and MTD pointer. Exported APIs include `register_mtd_blktrans()`, `deregister_mtd_blktrans()`, `add_mtd_blktrans_dev()`, `del_mtd_blktrans_dev()`, and `mtd_blktrans_cease_background()`.

## Control Flow
A translation driver calls `register_mtd_blktrans()`, which registers an MTD notifier, reserves a block major, adds the ops to `blktrans_majors`, and calls `add_mtd()` for existing MTDs. `add_mtd_blktrans_dev()` assigns a device number, initializes locking/refcounting, allocates a blk-mq tag set and disk, sets capacity/name/read-only state, and calls `device_add_disk()`. `mtd_queue_rq()` appends requests to a per-device list and drains it synchronously through `mtd_blktrans_work()`, which calls `do_blktrans_request()` under the device mutex. Removal tears down the disk, freezes/quiesces the queue, releases open devices, clears the MTD pointer, and drops references.

## Dependencies
The file depends on the block layer, blk-mq, `mtdcore.h` internals, and the global `mtd_table_mutex`. It registers as an MTD user so it receives add/remove notifications from `mtdcore.c`.

## Integration Points
`mtdblock.c` and `mtdblock_ro.c` register translation ops through this layer. MTD device add/remove events from `add_mtd_device()` and `del_mtd_device()` create or destroy corresponding block devices. The block device operations call back into translation-driver open/release/getgeo logic.

## Risks
The request worker runs while queue lock ownership is carefully dropped and reacquired; mistakes in translation callbacks can stall block I/O. Request handling maps only the first bio page for sector loops, so it assumes the current request segment layout matches the existing block-layer expectations. Registration order is handled lazily through the notifier, but comments acknowledge fragile init ordering.

## Test/Build Signals
The object is selected by `CONFIG_MTD_BLKDEVS`. Build checks should cover blk-mq API compatibility. Runtime tests should verify disk creation/removal on MTD hotplug, read/write/flush/discard request paths, open reference handling, and notifier cleanup on module exit.
