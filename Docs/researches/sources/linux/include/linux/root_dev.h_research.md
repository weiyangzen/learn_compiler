# Research: sources/linux/include/linux/root_dev.h

## Purpose
This header defines special root device identifiers and declares the global selected root device.

## Important APIs/Data Structures
The enum values are `Root_NFS`, `Root_CIFS`, `Root_Generic`, and `Root_RAM0`, built with `MKDEV()` from unnamed and ramdisk majors. `ROOT_DEV` is an external `dev_t`.

## Control Flow
There is no function control flow. Boot/root selection code writes or reads `ROOT_DEV` to represent the configured root target.

## Dependencies
The header depends on major number definitions, basic types, and `kdev_t` macros.

## Integration Points
Early boot, init, block, network-root, and filesystem mounting code use these constants to distinguish network, generic, and ramdisk root devices.

## Risks
The enum encodes device numbers, so changing majors/minors breaks boot-root interpretation. `ROOT_DEV` is global state and should only be modified by root selection paths.

## Test/Build Signals
Build boot/init code that references `ROOT_DEV`. Runtime tests include root-on-NFS, root-on-CIFS, generic block root, and initrd/ramdisk root configurations.
