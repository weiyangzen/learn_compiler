# Research: sources/linux/drivers/char/xillybus/xillybus_class.c

## Purpose
Implements the shared `/dev` class helper used by both Xillybus and XillyUSB. It allocates character-device numbers, creates device nodes from IDT-provided names, tracks units, and resolves inodes back to subsystem-private state.

## Important APIs/Data Structures
- `struct xilly_unit`: tracks one logical Xillybus/XillyUSB device’s cdev, major/minor range, generated name, node count, and owner private pointer.
- `xillybus_init_chrdev()`: allocates a major/minor range, adds the cdev, creates one device node per discovered stream, and records the unit.
- `xillybus_cleanup_chrdev()`: destroys all nodes and releases the cdev/range for a unit.
- `xillybus_find_inode()`: maps an inode’s major/minor back to the unit’s `private_data` and local index.
- Global `unit_list` and `unit_mutex`: serialization and lookup backbone.

## Control Flow
Module init registers the `xillybus` class. At runtime, discovery code calls `xillybus_init_chrdev()` with the parsed IDT names and node count. That function optionally enumerates a unique unit prefix, allocates a character-device range, installs a cdev, iterates over the NUL-separated names from the IDT, and creates one device node per minor. On teardown, `xillybus_cleanup_chrdev()` finds the matching unit by its stored private pointer, destroys the device nodes, removes the cdev, unregisters the range, and frees the unit record. File opens later use `xillybus_find_inode()` to recover the owning endpoint and channel index.

## Dependencies
- Character-device APIs, device-class registration, and Linux list/mutex helpers.
- NUL-separated device names supplied by Xillybus/XillyUSB discovery logic.

## Integration Points
This file is shared infrastructure for both `xillybus_core.c` and `xillyusb.c`. It is the only layer that knows how discovered channel names become visible `/dev` nodes, and it is the inode-to-private-state bridge used by both families’ file operations.

## Risks
IDT parsing assumptions are strict: a too-short or too-long NUL-separated name block is treated as a hard error. Device-node creation is partially rolled back on failure, so list/cdev cleanup must stay correct. Because the lookup key for cleanup is a raw `private_data` pointer, accidental reuse or stale pointers would be dangerous.

## Test/Build Signals
Build signals are exported-symbol linkage and successful class registration. Runtime signals include correct `/dev` node creation with expected names, successful inode lookup on open, and clean rollback if one device node fails to create.
