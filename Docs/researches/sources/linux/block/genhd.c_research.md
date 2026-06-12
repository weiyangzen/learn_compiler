# Research: sources/linux/block/genhd.c

## Purpose
This file is the generic disk core for the block layer. It owns `gendisk` allocation, registration, sysfs and procfs exposure, dynamic major/minor management, partition scanning triggers, disk teardown, and user-visible state such as capacity, read-only flags, and disk sequence numbers.

## Important APIs/Data Structures
- Exported lifecycle helpers include `set_capacity()`, `set_capacity_and_notify()`, `device_add_disk()`, `add_disk_fwnode()`, `del_gendisk()`, `invalidate_disk()`, `put_disk()`, and `set_disk_ro()`.
- `__alloc_disk_node()` and `__blk_alloc_disk()` allocate `struct gendisk`, its queue linkage, part0 block device, xarray partition table, BDI, and queue kobject.
- Major management uses `major_names[]`, `major_names_lock`, and `major_names_spinlock` for `__register_blkdev()` and `unregister_blkdev()`.
- Device-number extension space is managed by `ext_devt_ida`, `blk_alloc_ext_minor()`, and `blk_free_ext_minor()`.
- Sysfs and procfs glue includes `disk_attrs`, `disk_type`, `block_class`, `/proc/diskstats`, and `/proc/partitions`.

## Control Flow
- Disk construction starts with `__blk_alloc_disk()` or `__alloc_disk_node()`, which create the queue-linked `gendisk`, initialize partition table slot 0, and prepare the device model objects.
- `__add_disk()` validates queue and fops invariants, allocates dev_t space, registers the device, queue, `holders` and `slaves` directories, and BDI links.
- `add_disk_final()` publishes part0, optionally requests the first partition scan, unsuppresses uevents, and enables disk events.
- `disk_scan_partitions()` coordinates scanning with exclusive openers through `bd_prepare_to_claim()` and opens the whole disk to drive `bdev_disk_changed()`.
- `del_gendisk()` and `__del_gendisk()` unhash devices, mark the disk dead, drop partitions, unregister queue and BDI state, and drain in-flight queue activity before final release.
- Sysfs/procfs callbacks aggregate stats through `part_stat_read_all()` and inflight accounting helpers.

## Dependencies
- Depends on block queue, throttling, rq-qos, cgroup, trace, and badblock infrastructure from local and global block headers.
- Uses the device model, sysfs, procfs, xarray, IDA, runtime PM, and BDI subsystems heavily.

## Integration Points
- Calls into partition code through `disk_scan_partitions()` and `bdev_disk_changed()`.
- Supplies disk and partition device-model state consumed by `holder.c`, `core.c`, VFS block opens, udev, and procfs readers.
- Exposes exported symbols used by drivers that allocate or register `gendisk` instances.

## Risks
- Registration and teardown traverse many subsystems with strict ordering: queue state, partition xarray, BDI, sysfs links, and uevents must stay consistent.
- Surprise removal and dead-disk handling interact with filesystems and queue draining, so races can become I/O hangs or use-after-free defects.
- Dev_t allocation and reuse are sensitive because sysfs names and userspace events depend on stable publication order.

## Test/Build Signals
- Build success requires consistent definitions for `block_class`, queue helpers, and sysfs attribute groups across the block stack.
- High-value tests are add/remove disk cycles, capacity-change uevents, read-only toggles, dynamic-major allocation, partition rescans, procfs stat visibility, and surprise-removal paths.
