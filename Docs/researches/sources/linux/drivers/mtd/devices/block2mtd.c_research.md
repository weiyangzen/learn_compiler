# Research: sources/linux/drivers/mtd/devices/block2mtd.c

## Purpose
This file implements `block2mtd`, a driver that exposes a writable block device as an MTD RAM-like device. It is used for testing MTD users such as filesystems on block media and for devices like CompactFlash that appear as block devices.

## Important APIs and Data Structures
- Private state: `struct block2mtd_dev`, containing list node, opened block-device file, embedded `mtd_info`, and write mutex.
- Global list: `blkmtd_device_list`.
- MTD callbacks: `block2mtd_erase`, `block2mtd_read`, `block2mtd_write`, and `block2mtd_sync`.
- Setup path: `block2mtd_setup`, `block2mtd_setup2`, `add_device`, and `block2mtd_init`.
- Module parameter: `block2mtd=<dev>[,[<erasesize>][,<label>]]`.

## Control Flow
Parameter parsing copies the input, splits up to three comma-separated fields, parses optional erase size with suffix support, and calls `add_device`. `add_device` opens the block device by path or early boot lookup, rejects MTD block devices to avoid recursion, validates erase size divisibility, initializes an MTD RAM-style device, registers it, and links it into the global list.

Reads and writes operate through the block device's address-space pages. Reads copy from `read_mapping_page`. Writes and erases lock `write_mutex`, read pages, modify only changed pages, mark dirty, and call `balance_dirty_pages_ratelimited`. Sync calls `sync_blockdev`. Exit walks the device list, syncs, unregisters, destroys mutexes, invalidates mapping pages, drops the block-device file, and frees memory.

## Dependencies
The file depends on block-device APIs, address-space page cache operations, MTD core registration, module parameter handling, late initcalls, and early boot block-device lookup when built into the kernel.

## Integration Points
The driver registers MTD devices directly with `mtd_device_register`; it does not use map/chip probing. MTD users see type `MTD_RAM` and capabilities `MTD_CAP_RAM`. The module parameter is the main control plane, and built-in usage defers early boot parameters until `late_initcall`.

## Risks
This driver relies on page cache behavior and dirty-page writeback rather than direct block I/O. Erase size must divide the block-device size and operations are PAGE_SIZE-centered. There is no explicit wear or bad-block behavior because the backing device is not real raw flash. Parameter buffers have fixed maximum lengths, and the documented timeout field is not actually parsed from a fourth argument because only three tokens are accepted.

## Test and Build Signals
Build requires `CONFIG_MTD_BLOCK2MTD` and `BLOCK`. Runtime tests should create a device with a valid erase size, confirm MTD registration, run read/write/erase round-trips, verify sync writes back to the block device, reject recursive MTD block backing, and exercise built-in early boot parameter handling if relevant.
