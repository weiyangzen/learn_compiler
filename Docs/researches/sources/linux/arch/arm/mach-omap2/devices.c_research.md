# Research: sources/linux/arch/arm/mach-omap2/devices.c

## Purpose
This file contains a small piece of OMAP2+ platform-device setup: registration of the legacy `omap_vout` video output device when the relevant display configuration is enabled.

## Important APIs/Data Structures
The main data structures are `omap_vout_resource[]`, `omap_vout_dma_mask`, and the `omap_vout_device` `struct platform_device`. The exported helper is `omap_init_vout()`, with a stubbed zero-return implementation when video output support is not enabled.

## Control Flow
At build time, conditional compilation selects the resource array shape depending on `CONFIG_VIDEO_OMAP2_VOUT` and `CONFIG_FB_OMAP2_NUM_FBS`. At runtime, `omap_init_vout()` simply calls `platform_device_register(&omap_vout_device)` to expose the legacy device.

## Dependencies
It depends on generic Linux platform-device and DMA APIs plus local OMAP headers such as `common.h`, `control.h`, and `display.h`, though the implemented logic here is narrow.

## Integration Points
`display.c` calls `omap_init_vout()` as part of `omapdss_init_fbdev()`. The registered platform device is intended for legacy OMAP V4L2 display output support outside the fully DT-described device model.

## Risks
The file is simple. The main maintenance risk is legacy configuration drift, especially around the resource-array sizing tied to `CONFIG_FB_OMAP2_NUM_FBS`.

## Test/Build Signals
Build signals are successful conditional compilation under the relevant config combinations. Runtime signals are successful registration of the `omap_vout` platform device when display support initializes.
