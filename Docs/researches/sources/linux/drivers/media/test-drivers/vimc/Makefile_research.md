# Research: sources/linux/drivers/media/test-drivers/vimc/Makefile

## Purpose
`vimc/Makefile` defines the object composition for the Virtual Media Controller driver. It combines core, shared utilities, streaming, capture, processing, sensor, and lens objects into the `vimc` module or built-in object.

## Important APIs and Data Structures
The important build variable is `vimc-y`, which lists `vimc-core.o`, `vimc-common.o`, `vimc-streamer.o`, `vimc-capture.o`, `vimc-debayer.o`, `vimc-scaler.o`, `vimc-sensor.o`, and `vimc-lens.o`. `obj-$(CONFIG_VIDEO_VIMC)` gates final linkage.

## Control Flow
When `CONFIG_VIDEO_VIMC` is enabled, Kbuild links all `vimc-y` objects into `vimc.o`. Symbol references across entity types, such as `vimc_sensor_type` or `vimc_capture_type`, resolve inside that aggregate object.

## Dependencies
The Makefile depends on the Kconfig symbol `CONFIG_VIDEO_VIMC` and on all listed C files being present and buildable with the media subsystem headers selected by Kconfig.

## Integration Points
This file is the build glue between VIMC's modular entity implementation and kernel media test-driver build rules. It ensures `vimc-core.c` can call entity type callbacks implemented in separate translation units.

## Risks
Leaving out an entity object would break external type symbols declared in `vimc-common.h` or remove a topology node at link time. Adding new entity types requires updating both topology config in core and this object list.

## Test and Build Signals
A successful `CONFIG_VIDEO_VIMC` build should compile and link all eight objects into one driver. Linker errors around `vimc_*_type` or `vimc_streamer_s_stream()` would point to this file or object-list drift.
