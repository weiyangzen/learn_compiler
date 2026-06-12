# Research: sources/linux/drivers/vfio/mdev/mdev_private.h

## Purpose
This header shares internal mdev declarations among core, sysfs, and driver implementation files.

## Important APIs and Data Structures
It declares `mdev_bus_type`, `mdev_device_groups`, helper macros `to_mdev_type_attr()` and `to_mdev_type()`, parent sysfs helpers, mdev sysfs helpers, and create/remove prototypes.

## Control Flow
There is no runtime control flow in the header. It defines the internal call graph: core code calls sysfs creation/removal, sysfs code calls mdev create/remove, and driver code exposes the bus.

## Dependencies
It depends on mdev types from `linux/mdev.h` and standard container macros through included users.

## Integration Points
All three mdev source files include this header to avoid exporting internal sysfs and creation helpers outside the mdev module boundary.

## Risks
Prototype drift would break the aggregate `mdev.o` build. The conversion macros assume the embedded-object layout of `struct mdev_type_attribute` and `struct mdev_type`.

## Test and Build Signals
Compile-time signals are successful resolution of shared prototypes and macros across `mdev_core.c`, `mdev_sysfs.c`, and `mdev_driver.c`.
