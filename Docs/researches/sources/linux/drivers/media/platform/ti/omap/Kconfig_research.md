# Research: sources/linux/drivers/media/platform/ti/omap/Kconfig

## Purpose
This Kconfig file defines build options for the OMAP2/OMAP3 V4L2 display driver and optional VRFB support.

## Important APIs/Data Structures
The main symbol is `VIDEO_OMAP2_VOUT`, a tristate option for the OMAP2/3 V4L2 display driver. It depends on V4L platform drivers, MMU, framebuffer availability or compile-test without `FB_OMAP2`, OMAP2/OMAP3 architecture or compile-test, and `VIDEO_DEV`. It selects `VIDEOBUF2_DMA_CONTIG` and selects `OMAP2_VRFB` on OMAP2/OMAP3.

`VIDEO_OMAP2_VOUT_VRFB` is a bool defaulting to yes when `VIDEO_OMAP2_VOUT` is enabled and either `OMAP2_VRFB` or `COMPILE_TEST` is available.

## Control Flow
There is no runtime control flow. At configuration time these symbols decide whether the OMAP video output objects and optional VRFB object are included by the local Makefile.

## Dependencies
The options depend on the V4L2 platform-driver stack, MMU, framebuffer configuration, OMAP architecture symbols or compile-test, and vb2 DMA-contig support. VRFB support depends on either the OMAP2 VRFB subsystem or compile-test.

## Integration Points
The adjacent OMAP Makefile consumes `CONFIG_VIDEO_OMAP2_VOUT` and `CONFIG_VIDEO_OMAP2_VOUT_VRFB` to build `omap-vout.o` from core, library, and optional VRFB objects.

## Risks
The dependency expression around `FB_OMAP2` and compile-test is subtle; incorrect changes could make the driver build in unsupported framebuffer configurations. VRFB is selected on OMAP2/3 but conditionally compiled through a separate bool, so source files must tolerate builds with and without VRFB.

## Test/Build Signals
Run OMAP2/OMAP3 defconfig-style builds, `COMPILE_TEST` builds with `FB_OMAP2=n`, and builds with VRFB enabled/disabled. Expected objects are controlled by the adjacent Makefile.
