# Research: sources/linux/drivers/staging/media/atomisp/i2c/Makefile

## Purpose
This Makefile builds AtomISP I2C sensor driver objects selected by Kconfig.

## Important APIs/Data Structures
It maps `CONFIG_VIDEO_ATOMISP_GC2235` to `atomisp-gc2235.o` and `CONFIG_VIDEO_ATOMISP_OV2722` to `atomisp-ov2722.o`.

## Control Flow
kbuild compiles each sensor object only when its tristate configuration is enabled.

## Dependencies
It depends on the local sensor Kconfig symbols and source files.

## Integration Points
The file connects AtomISP sensor subdev sources to the kernel build.

## Risks
The sensor object names must remain synchronized with Kconfig and source filenames.

## Test/Build Signals
Build signals include `atomisp-gc2235.o` compiling when `CONFIG_VIDEO_ATOMISP_GC2235` is set.
