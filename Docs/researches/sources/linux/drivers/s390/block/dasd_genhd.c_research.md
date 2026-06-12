# Research: sources/linux/drivers/s390/block/dasd_genhd.c

## Purpose
`dasd_genhd.c` owns the Linux block-layer `gendisk` lifecycle for DASD devices. It allocates blk-mq tag sets and disks, assigns stable `dasd*` names, registers major 94, scans partitions after a device becomes usable, and tears down partitions when a DASD goes offline.

## Important APIs/Data Structures
The central APIs are `dasd_gendisk_alloc()`, `dasd_gendisk_free()`, `dasd_scan_partitions()`, `dasd_destroy_partitions()`, `dasd_gendisk_init()`, and `dasd_gendisk_exit()`. The local `dasd_name_format()` converts a DASD device index into names such as `dasda`, `dasdaa`, and later sequences. Module parameters `queue_depth` and `nr_hw_queues` seed each `struct dasd_block` blk-mq tag set.

The file works mainly with `struct dasd_block`, `struct dasd_device`, `struct blk_mq_tag_set`, `struct queue_limits`, `struct gendisk`, and the shared `dasd_device_operations` and `dasd_mq_ops` declared in `dasd_int.h`.

## Control Flow
During device setup, `dasd_gendisk_alloc()` verifies that the DASD index fits the static DASD minor range, initializes `block->tag_set`, allocates a blk-mq disk, fills major/minor/fops/name/read-only state, links the CCW device to the disk, sets zero capacity, and calls `device_add_disk()`. Failure paths release the tag set and disk consistently.

Partition discovery opens the just-added disk with `bdev_file_open_by_dev()`, serializes `bdev_disk_changed()` with the disk `open_mutex`, then stores the open file in `block->bdev_file` to prevent offline while scanning is still represented by an open block device. `dasd_destroy_partitions()` reverses that by clearing `bdev_file`, forcing partition invalidation, and dropping the file reference.

## Dependencies
This file depends on the block layer, blk-mq, static DASD major/minor definitions, the DASD core state in `dasd_int.h`, and the DASD device-to-gendisk sysfs linkage helpers. It uses kernel file and block-device helpers rather than raw partition parsing.

## Integration Points
The DASD core calls these helpers when a DASD block object transitions into or out of online use. `dasd_ioctl.c` and other consumers rely on `dasd_device_from_gendisk()` to recover DASD state through `gdp->private_data`/sysfs linkage. The registered disk exposes `dasd_device_operations`, so block opens, ioctls, and I/O dispatch enter the DASD core.

## Risks
Name generation and minor assignment are externally visible ABI; changing either can break device naming and partition numbering. The partition scan intentionally keeps a block-device file open, so ordering around `block->bdev_file` matters for offline safety. Queue depth and hardware queue parameters are module-wide and unchecked here beyond blk-mq allocation failure. A failed `device_add_disk()` must leave no live tag set or private disk pointer.

## Test/Build Signals
Build signals include successful compilation with DASD block support and resolution of `dasd_mq_ops` and `dasd_device_operations`. Runtime signals include disks appearing as `dasd*` under major 94, correct read-only propagation, partition rescans succeeding without offline races, clean disk removal, and no leaked blk-mq tag sets after add failures.
