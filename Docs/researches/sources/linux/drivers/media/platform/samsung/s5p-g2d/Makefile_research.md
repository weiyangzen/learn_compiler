# Research: sources/linux/drivers/media/platform/samsung/s5p-g2d/Makefile

## Purpose
This Makefile defines how the Samsung G2D driver is linked into the kernel build.

## Important APIs/Data Structures
It defines `s5p-g2d-objs := g2d.o g2d-hw.o` and adds `s5p-g2d.o` under `obj-$(CONFIG_VIDEO_SAMSUNG_S5P_G2D)`.

## Control Flow
There is no runtime control flow. Build control is conditional on the Kconfig symbol; when enabled, the core V4L2 mem2mem implementation and hardware register helper object are linked together.

## Dependencies
The Makefile depends on the Kbuild object naming convention and the `VIDEO_SAMSUNG_S5P_G2D` configuration symbol.

## Integration Points
`g2d.c` calls functions implemented in `g2d-hw.c`; linking both into `s5p-g2d.o` satisfies those references and creates the platform driver module/built-in object.

## Risks
Removing either object breaks linkage. Adding new helper files requires updating this object list.

## Test/Build Signals
The build signal is successful generation of `s5p-g2d.o` when `CONFIG_VIDEO_SAMSUNG_S5P_G2D` is enabled.
