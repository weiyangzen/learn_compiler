# Research: sources/linux/fs/proc/devices.c

## Purpose
`devices.c` implements `/proc/devices`, which lists registered character devices and, when block support is enabled, block devices by major number.

## Important APIs/Data Structures
The file defines `devinfo_show()`, seq callbacks `devinfo_start()`, `devinfo_next()`, `devinfo_stop()`, `devinfo_ops`, and `proc_devices_init()`. It uses `CHRDEV_MAJOR_MAX`, `BLKDEV_MAJOR_MAX`, `chrdev_show()`, and optional `blkdev_show()`.

## Control Flow
`proc_devices_init()` creates a permanent seq proc entry named `devices`. The seq iterator uses the current `loff_t` position as the major-number cursor. `devinfo_show()` emits the character-device heading at position zero, calls `chrdev_show()` for character majors, then, under `CONFIG_BLOCK`, subtracts the character range and emits block-device heading and entries for block majors.

## Dependencies
The implementation depends on procfs, seq_file, character device registration internals exposed through `chrdev_show()`, optional block-device support, and proc internal helper `pde_make_permanent()`.

## Integration Points
The file contributes the root-level `/proc/devices` ABI. It integrates character and block device registries into a simple text report consumed by device-management tools and diagnostics.

## Risks
The iteration bounds must match the major-number ranges expected by `chrdev_show()` and `blkdev_show()`. With `CONFIG_BLOCK` disabled, the iterator still ranges over the combined max expression, so output behavior depends on the availability and values of the block constants in that configuration. Marking the entry permanent means removal attempts should be rejected elsewhere.

## Test/Build Signals
Build signals include procfs builds with and without `CONFIG_BLOCK`. Runtime signals include headings appearing in the correct order, registered majors being listed, lseek/partial read behavior working through seq_file, and the proc entry persisting as permanent.
