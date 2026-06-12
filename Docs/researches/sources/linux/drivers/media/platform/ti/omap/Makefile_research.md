# Research: sources/linux/drivers/media/platform/ti/omap/Makefile

## Purpose
This Makefile builds the OMAP2/OMAP3 video output driver aggregate object and conditionally includes VRFB support.

## Important APIs/Data Structures
The build aggregate is `omap-vout`. Its always-included objects are `omap_vout.o` and `omap_voutlib.o`. `omap_vout_vrfb.o` is added when `CONFIG_VIDEO_OMAP2_VOUT_VRFB` is enabled. `obj-$(CONFIG_VIDEO_OMAP2_VOUT) += omap-vout.o` emits the aggregate when the main Kconfig option is enabled.

## Control Flow
There is no runtime control flow. Kbuild evaluates the `omap-vout-y` and `omap-vout-$(...)` variables to construct the final built-in or module object list.

## Dependencies
This file depends on `CONFIG_VIDEO_OMAP2_VOUT` and `CONFIG_VIDEO_OMAP2_VOUT_VRFB` from the adjacent Kconfig. The C files depend on OMAP display, V4L2, framebuffer, and vb2 DMA-contig infrastructure outside this listed file set.

## Integration Points
The Makefile is the build integration point for OMAP display sources in the same directory. It ensures the common output implementation and helper library are linked together and adds VRFB transformations only when configured.

## Risks
Object aggregation means symbol visibility and module initialization are determined by the combined `omap-vout` target. If VRFB config changes without updating this Makefile, builds may miss optional rotation/VRFB support or try to compile unavailable code.

## Test/Build Signals
Build with `CONFIG_VIDEO_OMAP2_VOUT=m/y` and with `CONFIG_VIDEO_OMAP2_VOUT_VRFB` toggled. Expected output is an `omap-vout` module or built-in object containing the core and library objects, plus VRFB only when selected.
