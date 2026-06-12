# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/Kconfig

## Purpose
This Kconfig entry exposes the Samsung S5P/Exynos JPEG codec mem2mem driver as `VIDEO_SAMSUNG_S5P_JPEG`.

## Important APIs/Data Structures
The key symbol is `VIDEO_SAMSUNG_S5P_JPEG`, a tristate option for S5P, Exynos3250, and Exynos4 JPEG codec support. It selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.

## Control Flow
There is no runtime control flow. Configuration enables or disables compilation of the JPEG codec driver.

## Dependencies
It depends on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and either `ARCH_S5PV210`, `ARCH_EXYNOS`, or `COMPILE_TEST`.

## Integration Points
The Makefile consumes this symbol to build `s5p-jpeg.o`, combining the common JPEG core with S5P, Exynos4, and Exynos3250 hardware helpers. The selected V4L2/vb2 features are required by `jpeg-core.c`.

## Risks
Architecture dependency changes can remove hardware-specific build coverage. Missing selected mem2mem or DMA-contig support would break the driver’s queue model.

## Test/Build Signals
Enabling this symbol should compile the JPEG core and helper objects and register the platform driver for matching Device Tree compatibles.
