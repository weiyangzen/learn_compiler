# Research: sources/linux/drivers/media/usb/hdpvr/Makefile

## Purpose
Describes how the HD PVR driver is assembled by kbuild. It groups the driver implementation objects into a single `hdpvr` module or built-in object.

## Important APIs/Data Structures
- `hdpvr-objs` lists `hdpvr-control.o`, `hdpvr-core.o`, `hdpvr-video.o`, and `hdpvr-i2c.o`.
- `obj-$(CONFIG_VIDEO_HDPVR) += hdpvr.o` connects the object group to the Kconfig symbol.

## Control Flow
When `CONFIG_VIDEO_HDPVR` is enabled, kbuild compiles each listed translation unit, links them into `hdpvr.o`, and then either links it built-in or emits `hdpvr.ko` depending on tristate value.

## Dependencies
Depends on the sibling Kconfig symbol and on the include/module dependencies declared inside the C files. No special include paths or conditional object fragments are defined here.

## Integration Points
Integrates the core USB probe/disconnect code, hardware-control helpers, V4L2 read/ioctl path, and optional I2C adapter implementation into one driver binary.

## Risks
All four objects are unconditionally linked when the driver is enabled. `hdpvr-i2c.c` internally compiles most content only when `CONFIG_I2C` is enabled, so source guards must remain correct.

## Test/Build Signals
A successful build should show the four objects linked into `hdpvr.o`. Missing symbols usually indicate one of the C files or media subsystem dependencies drifted from this Makefile grouping.
