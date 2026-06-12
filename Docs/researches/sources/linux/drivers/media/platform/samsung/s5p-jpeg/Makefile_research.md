# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/Makefile

## Purpose
This Makefile defines the object composition for the Samsung S5P/Exynos JPEG codec driver.

## Important APIs/Data Structures
It defines `s5p-jpeg-objs := jpeg-core.o jpeg-hw-exynos3250.o jpeg-hw-exynos4.o jpeg-hw-s5p.o` and links them as `s5p-jpeg.o` when `CONFIG_VIDEO_SAMSUNG_S5P_JPEG` is enabled.

## Control Flow
There is no runtime flow. Build flow links the common V4L2 mem2mem driver with all supported hardware register helper implementations.

## Dependencies
It depends on the Kbuild object list and the `VIDEO_SAMSUNG_S5P_JPEG` config symbol.

## Integration Points
`jpeg-core.c` calls helper functions implemented by the three hardware files, so all four objects must be linked into the driver.

## Risks
Adding a new JPEG hardware variant requires updating this object list if it needs a new helper file. Removing any listed helper breaks references in the core.

## Test/Build Signals
The build signal is successful generation of `s5p-jpeg.o` with all helper objects included.
