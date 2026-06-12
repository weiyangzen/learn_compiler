# Research: sources/linux/arch/arm/mach-omap2/fb.c

## Purpose
This file registers legacy framebuffer-related helper devices for OMAP platforms. It covers both VRFB memory-window registration and the legacy `omapfb` platform device.

## Important APIs/Data Structures
Important items are the OMAP2 and OMAP3 VRFB resource tables, the `omap_fb_device` platform device, and the exported init helpers `omap_init_vrfb()` and `omap_init_fb()`. `omapfb_config` and `omap_fb_dma_mask` provide the minimal platform-data and DMA setup for `omapfb`.

## Control Flow
When `CONFIG_OMAP2_VRFB` is enabled, `omap_init_vrfb()` selects the correct resource table based on CPU family and registers an `omapvrfb` platform device using `platform_device_register_resndata()`. When `CONFIG_FB_OMAP2` is enabled, `omap_init_fb()` registers the `omapfb` platform device. Otherwise each helper falls back to a trivial zero-return stub.

## Dependencies
It depends on Linux platform-device and DMA APIs, `linux/omapfb.h`, and local `soc.h` and `display.h`.

## Integration Points
`display.c` calls these helpers during DSS helper initialization. The created platform devices are part of the legacy non-DT display stack.

## Risks
This is legacy integration code with hardcoded VRFB address windows. The risk is primarily configuration drift or use on unsupported SoCs; the helper already returns zero for unrecognized CPU families in the VRFB path.

## Test/Build Signals
Build signals are successful compilation under the relevant display config options. Runtime signals are successful registration of `omapvrfb` and `omapfb` when legacy display support is enabled.
