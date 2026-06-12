# Research: sources/linux/drivers/media/platform/sunxi/sun8i-di/Makefile

## Purpose
This Makefile builds the Allwinner deinterlace mem2mem driver.

## Important APIs/Data Structures
The only Kbuild rule is `obj-$(CONFIG_VIDEO_SUN8I_DEINTERLACE) += sun8i-di.o`.

## Control Flow
When the Kconfig symbol is enabled, Kbuild compiles and links `sun8i-di.c` as `sun8i-di.o`.

## Dependencies
It depends on the config symbol and implementation/header pair `sun8i-di.c` and `sun8i-di.h`.

## Integration Points
The object registers a platform driver named `sun8i-di` that provides a V4L2 mem2mem video device.

## Risks
The Makefile is minimal; filename or symbol drift is the main risk.

## Test/Build Signals
Successful build under `CONFIG_VIDEO_SUN8I_DEINTERLACE=y/m` validates this file.
