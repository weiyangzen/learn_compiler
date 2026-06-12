# Research: sources/linux/drivers/vfio/mdev/Kconfig

## Purpose
This Kconfig file defines the mediated device core build symbol.

## Important APIs and Data Structures
It declares `VFIO_MDEV` as a tristate symbol. The implementation is split across `mdev_core.c`, `mdev_sysfs.c`, and `mdev_driver.c`.

## Control Flow
The symbol is selected by providers or configurations that need mediated devices. When enabled, the VFIO top-level Makefile descends into `drivers/vfio/mdev`.

## Dependencies
No explicit dependencies are listed in this file. Practical users depend on VFIO, sysfs, a parent driver exposing mdev types, and an mdev driver.

## Integration Points
`VFIO_MDEV` controls the build of the mdev bus, parent registration API, mdev sysfs creation/removal, and driver registration API.

## Risks
Because the symbol has no prompt or direct dependencies here, incorrect selects by provider drivers can expose mdev core in unsupported configurations.

## Test and Build Signals
The main signal is that selecting `VFIO_MDEV` builds `mdev.o` from the local Makefile and registers the mdev bus during subsystem init.
