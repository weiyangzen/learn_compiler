# Research: sources/linux/drivers/accel/rocket/Makefile

## Purpose
Describes how the Rocket driver is assembled into the kernel or module when `CONFIG_DRM_ACCEL_ROCKET` is enabled.

## Important APIs/Data Structures
The build target is `rocket.o`, composed from `rocket_core.o`, `rocket_device.o`, `rocket_drv.o`, `rocket_gem.o`, and `rocket_job.o`.

## Control Flow
No runtime flow. Kbuild uses this file to collect the Rocket translation units into one module/object.

## Dependencies
Directly depends on the `CONFIG_DRM_ACCEL_ROCKET` symbol defined in `Kconfig`.

## Integration Points
This file is the linkage map for the whole Rocket driver; every file listed here contributes required symbols referenced by the others.

## Risks
If a new source file is added to the Rocket subsystem and omitted here, the code may compile partially but fail at link time or silently exclude functionality.

## Test/Build Signals
The primary signal is successful `rocket.o` linkage when the config is enabled. Object list order also documents the expected subsystem composition.
