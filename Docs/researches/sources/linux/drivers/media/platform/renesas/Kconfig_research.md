# Research: sources/linux/drivers/media/platform/renesas/Kconfig

## Purpose
This Kconfig file defines the Renesas media platform driver menu entries. It covers V4L capture/output drivers, sourced Renesas subdirectories, mem2mem video processing drivers, and an SDR receiver driver.

## Important APIs/data structures
The file defines symbols for `VIDEO_RENESAS_CEU`, `VIDEO_RCAR_CSI2`, `VIDEO_SH_VOU`, `VIDEO_RENESAS_FCP`, `VIDEO_RENESAS_FDP1`, `VIDEO_RENESAS_JPU`, `VIDEO_RENESAS_VSP1`, and `VIDEO_RCAR_DRIF`. It sources Kconfig files for `rcar-isp`, `rcar-vin`, `rzg2l-cru`, and `rzv2h-ivc`. Dependencies distinguish V4L platform drivers, V4L mem2mem drivers, SDR platform drivers, architecture support, OF, I2C, and FCP companion requirements.

## Control flow
During configuration, this file presents the Renesas media platform options and recursively evaluates the sourced subdirectory Kconfig files. The selected symbols later control object inclusion in the Renesas Makefile and child subdirectory Makefiles.

## Dependencies
The symbols depend on combinations of `V4L_PLATFORM_DRIVERS`, `V4L_MEM2MEM_DRIVERS`, `SDR_PLATFORM_DRIVERS`, `VIDEO_DEV`, `ARCH_RENESAS`, `ARCH_SHMOBILE`, `ARCH_R7S72100`, `COMPILE_TEST`, `OF`, and I2C. Several symbols select media controller, V4L2 subdev API, vb2 DMA-contig/vmalloc, V4L2 mem2mem, V4L2 fwnode, reset controller, or async support.

## Integration points
This file is the user-visible configuration entry point for Renesas capture, CSI-2 receiver, SuperH output, FCP, FDP1, JPU, VSP1, and DRIF support. It coordinates with `sources/linux/drivers/media/platform/renesas/Makefile`, where the same symbols gate object files.

## Risks
Dependency mistakes can expose drivers without required framework support or hide buildable drivers from compile-test. FCP dependency expressions for FDP1 and VSP1 are important on ARM64 because those modules can require the companion FCP driver. Source path drift would break Kconfig parsing.

## Test/build signals
`make menuconfig` should show the Renesas sections under the media platform hierarchy. Enabling each symbol as built-in or module should cause the corresponding object or child directory to build, with selected framework symbols present.
