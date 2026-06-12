# Research: sources/linux/include/linux/blkdev.h

## Purpose
`blkdev.h` is the broad public kernel header for block devices, disks, request queues, queue limits, disk registration, bio submission, block-device opening/claiming, I/O accounting, discard/zeroout/flush helpers, and block device operations. It ties `struct block_device`, `struct gendisk`, and `struct request_queue` into the usable block-device interface.

## Important APIs/Data Structures
- Disk metadata: `struct partition_meta_info`, `struct gendisk`, disk flags, `disk_openers()`, `disk_has_partscan()`, `disk_to_dev()`, `disk_devt()`.
- Integrity and limits: `struct blk_integrity`, `enum blk_integrity_checksum`, `struct queue_limits`, block features `BLK_FEAT_*`, queue flags, and inline queue/bdev limit accessors.
- Queue object: `struct request_queue` with limits, mq fields, queue flags, freeze/quiesce state, queue data, optional PM, crypto, cgroup, tracing, throttling, and lockdep state.
- Registration and lifecycle: `add_disk_fwnode()`, `device_add_disk()`, `add_disk()`, `del_gendisk()`, `blk_cleanup_disk()`, `blk_alloc_disk()`, queue registration, and queue references.
- Submission and splitting: `submit_bio_noacct()`, `bio_split_to_limits()`, `bio_submit_split_bioset()`, `blk_queue_enter()`, `blk_queue_exit()`, `blk_sync_queue()`.
- Limits management: `queue_limits_start_update()`, commit/cancel helpers, `queue_limits_set()`, `blk_validate_limits()`, `blk_stack_limits()`, `queue_limits_stack_bdev()`, and disable helpers for discard, secure erase, and write zeroes.
- Block operations: `struct block_device_operations` with open/release/ioctl/compat ioctl, geometry, zone reporting, ownership, swap activation, unique id, and submit hooks.
- Utility I/O: `blkdev_issue_flush()`, discard, secure erase, zeroout, filesystem block discard/zeroout wrappers, freeze/thaw, blocksize, lookup, stat, and holder APIs.

## Control Flow
Drivers allocate a disk or queue, initialize limits and operations, register it with the device model, and submit bios through the queue or driver-specific submit hook. Queue limits updates are staged, validated, and committed, often under freeze to stop conflicting I/O. Runtime I/O paths query queue and bdev helpers for alignment, segment, cache, discard, zone, atomic-write, and DMA constraints before splitting and dispatch. Open/claim APIs serialize exclusive ownership and holder relationships.

## Dependencies
This header includes the core block types plus device, list, workqueue, completion, wait, bio, GFP, kdev, RCU, percpu-ref, zoned block, scheduler, sbitmap, uuid, xarray, file, and lockdep headers. It forward-declares many optional subsystem types including crypto profiles, tracing, queue stats, and reservation operations.

## Integration Points
`blk-mq.h` depends on this file for request queues and disk allocation. `blk-crypto.h` registers crypto profiles through `blk_crypto_register()`. `blk-integrity.h` uses queue limits and integrity definitions. Filesystems use bdev open, freeze, discard, zeroout, and sync helpers. Device drivers implement `block_device_operations` and configure queue limits here.

## Risks
This is a large cross-subsystem ABI-like header, so layout, flag, and helper changes have wide blast radius. Queue limits must remain internally consistent or I/O splitting and DMA mapping can break. Disk lifetime, holder state, freeze/thaw, and queue reference APIs are easy to race. Optional features such as zoned devices, atomic writes, crypto, and integrity require conservative fallbacks for devices that do not advertise support.

## Test/Build Signals
Build with broad block configurations: mq, zoned, cgroup, PM, tracing, integrity, crypto, DAX, and atomic writes. Runtime signals include successful disk add/remove, partition scanning, queue limit updates, open/claim exclusivity, discard/zeroout/flush behavior, freeze/thaw, and no lockdep or refcount warnings under hotplug and stress I/O.
