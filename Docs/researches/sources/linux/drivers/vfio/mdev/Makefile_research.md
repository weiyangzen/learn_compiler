# Research: sources/linux/drivers/vfio/mdev/Makefile

## Purpose
This Makefile builds the mediated device core object.

## Important APIs and Data Structures
It composes `mdev.o` from `mdev_core.o`, `mdev_sysfs.o`, and `mdev_driver.o`, controlled by `CONFIG_VFIO_MDEV`.

## Control Flow
Kbuild links all three implementation files whenever the mdev core is enabled as built-in or module.

## Dependencies
The controlling dependency is `CONFIG_VFIO_MDEV`; runtime dependencies come from mdev core use of sysfs, device model, and bus registration.

## Integration Points
This file integrates the mdev parent/device lifecycle, sysfs ABI, and bus driver registration code into one build artifact.

## Risks
All three objects are required together. Omitting one would break exported APIs or sysfs behavior, so future split changes must update this aggregate list carefully.

## Test and Build Signals
Expected signals are successful creation of `mdev.o`, exported mdev parent/driver APIs, and subsystem registration of the `mdev` bus.
