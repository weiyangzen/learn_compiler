# Research: sources/linux/drivers/mtd/mtdcore.c

## Purpose
This file is the core MTD registration, lifetime, notification, and access wrapper implementation. It owns the MTD class, device IDR, `/proc/mtd`, debugfs, NVMEM registration, character-device initialization, partition registration orchestration, and exported MTD operation wrappers.

## Important APIs/Data Structures
Global state includes `mtd_class`, `mtd_idr`, `mtd_table_mutex`, `mtd_notifiers`, `mtd_bdi`, and debugfs state. Major exported APIs include `add_mtd_device()`, `del_mtd_device()`, `mtd_device_parse_register()`, `mtd_device_unregister()`, `register_mtd_user()`, `unregister_mtd_user()`, `get_mtd_device()`, `put_mtd_device()`, `mtd_read()`, `mtd_write()`, `mtd_erase()`, `mtd_read_oob()`, `mtd_write_oob()`, OOB layout helpers, OTP helpers, lock/bad-block helpers, `mtd_writev()`, and `mtd_kmalloc_up_to()`.

## Control Flow
`init_mtd()` registers the MTD class, backing device info, `/proc/mtd`, char major, and debugfs root. MTD drivers typically call `mtd_device_parse_register()`, which sets defaults, adds OTP NVMEM providers, optionally registers a partitioned master, prepares virtual concat nodes, parses partitions or fallback tables, creates virtual concat joins, and registers reboot notifiers. `add_mtd_device()` assigns an ID, validates callback combinations and erase requirements, computes shifts/masks, unlocks power-up-locked devices, registers sysfs devices and read-only char nodes, adds NVMEM/debugfs entries, notifies MTD users, and handles rootfs selection. Unregistration reverses partitions, virtual concat, NVMEM, reboot notifier, and core device registration. Access wrappers validate ranges/permissions, translate partition offsets to master offsets, handle SLC-on-MLC emulation, normalize ECC return codes, and update partition ECC stats.

## Dependencies
The file depends on driver core, IDR, procfs, debugfs, backing-dev info, nvmem, reboot notifiers, LED triggers, OF nodes, partition parsing, virtual concat, and many MTD public structures. It calls `init_mtdchar()` from `mtdchar.c` through internal declarations in `mtdcore.h`.

## Integration Points
All map, NAND, SPI-NOR, UBI glue, block translation, char, partition, concat, and oops users ultimately interact with this file. MTD notifiers connect dynamic MTD registration to block devices and panic logging. The core wrappers are the stable API used by consumers instead of directly invoking driver callbacks.

## Risks
Registration and removal are heavily lifetime-sensitive: IDR entries, device refs, module refs, NVMEM providers, OF node refs, and partition refs must unwind in the right order. Wrapper semantics for ECC, OOB, partition offsets, and SLC-on-MLC emulation are subtle and cross-cutting. `mtd_device_parse_register()` tolerates some repeated-call behavior, but comments identify duplicate partition registration as a known hazard.

## Test/Build Signals
This file is built into the core `mtd` object. Tests should cover MTD add/remove, notifier ordering, sysfs/proc/debugfs visibility, char-device registration, partition parsing fallback behavior, NVMEM/OTP registration, read/write/OOB range validation, ECC status normalization, bad-block operations, and cleanup with virtual concat enabled.
