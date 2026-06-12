# Research: sources/linux/drivers/s390/block/dcssblk.c

## Purpose
`dcssblk.c` implements the s390 block driver for DCSS memory segments. It lets users load named DCSS segments as block devices, optionally expose aligned segments through DAX, switch sharing/local behavior, save modified segments, and remove devices through sysfs.

## Important APIs/Data Structures
Important objects are `struct dcssblk_dev_info` for each block device and `struct segment_info` for each loaded segment in a multi-segment device. The root sysfs attributes are `add` and `remove`; per-device attributes include `shared`, `save`, and `seglist`. Block operations are `dcssblk_open()`, `dcssblk_release()`, and `dcssblk_submit_bio()`. DAX operations are `dcssblk_dax_direct_access()` and `dcssblk_dax_zero_page_range()`.

The module parameter `segments=` can preload comma-separated segment specifications, including local mode.

## Control Flow
Init registers a root `dcssblk` device, creates root sysfs files, registers a dynamic block major, initializes the device list semaphore, and processes the `segments` parameter. Writing a segment name or colon-separated contiguous segment list to `add` loads segments, validates names and continuity, allocates a disk with 4 KiB logical blocks, registers the device, optionally creates a DAX mapping for subsection-aligned ranges, and publishes the disk.

I/O requires page-aligned sectors and page-sized bio segments. Reads and writes copy directly between bio pages and DCSS virtual addresses, while read-only segment types reject writes. Removal refuses in-use devices, unloads segments, removes DAX and gendisk state, and unregisters the device. Release triggers deferred `segment_save()` when `save_pending` is set and the open count reaches zero.

## Dependencies
This file depends on the block layer, sysfs device attributes, root devices, DAX, devm memory hotplug-style mappings, `asm/extmem.h` segment load/save/share APIs, and s390 direct mapping assumptions for DCSS addresses.

## Integration Points
Users interact through `/sys/devices/dcssblk/add`, `/sys/devices/dcssblk/remove`, and per-device attributes. The block layer sees `dcssblkN` disks with no partitions. DAX-aware filesystems and direct-access consumers integrate through the registered DAX device when alignment permits.

## Risks
The driver performs direct memory copies and demands strict page alignment; any relaxation can corrupt data or produce partial I/O bugs. Multi-segment devices require continuous physical ranges. Save/share state is tied to segment type and open count, so removal or release ordering matters. DAX setup has multiple resource lifetimes: pgmap, dax device, disk, and sysfs device must unwind in the right order.

## Test/Build Signals
Build signals include `CONFIG_DAX`, block, and s390 extmem support. Runtime validation should cover adding/removing one and multiple contiguous segments, duplicate-name rejection, read-only segment write failure, save-on-close behavior, local/shared toggling, DAX enabled only for subsection-aligned ranges, and clean unload with no active users.
