# Research: sources/linux/arch/arm/mach-omap2/display.c

## Purpose
This file provides OMAP2+ display-subsystem integration glue. It registers legacy DSS helper devices, populates DT child devices for DSS, configures OMAP4 DSI pad muxing, and implements a DSS reset sequence that safely disables outputs before reset.

## Important APIs/Data Structures
Important items include the static `omap_display_device` platform device, the optional `omap4_dsi_mux_syscon` regmap, and the exported `omap_dss_reset(struct omap_hwmod *oh)`. Helper functions include `omap4_dsi_mux_pads()`, `omap_dsi_enable_pads()`, `omap_display_get_version()`, `omapdss_init_fbdev()`, `omapdss_find_dss_of_node()`, `omapdss_init_of()`, and `dispc_disable_outputs()`. `struct omap_dss_board_info` and `struct omap_dss_dispc_dev_attr` are key integration structures.

## Control Flow
When `CONFIG_FB_OMAP2` is enabled, `omapdss_init_of()` finds a DSS DT node, checks availability, locates the main DSS platform device, populates its child devices, and then calls `omapdss_init_fbdev()`. That helper derives the DSS version from SoC revision checks, registers the `omapdss` helper device, then registers VRFB, framebuffer, and VOUT helper devices and optionally resolves the OMAP4 padconf syscon. The reset path `omap_dss_reset()` enables optional clocks, calls `dispc_disable_outputs()` to quiesce enabled display managers, clears SDI or PLL state on OMAP3430, clears `DSS_CONTROL`, waits for reset done, and then disables the optional clocks again.

## Dependencies
It depends on Linux platform-device, OF, regmap, syscon, and delay APIs; local OMAP headers `omap_hwmod.h`, `omap_device.h`, `common.h`, `soc.h`, `iomap.h`, `control.h`, `display.h`, and `prm.h`; and framebuffer or DSS platform-data interfaces.

## Integration Points
This file is the glue between the OMAP machine layer and the DSS subsystem. It calls `omap_init_vrfb()`, `omap_init_fb()`, and `omap_init_vout()`, uses control-module bitfields from `control.h` for DSI pad muxing, and exposes `omap_dss_reset()` through `common.h` for hwmod reset integration.

## Risks
The reset flow is hardware-sensitive. Failing to disable active display managers before reset can wedge the subsystem, which is why `dispc_disable_outputs()` waits for the relevant framedone or sync interrupts. The SoC version-detection logic is also dense and revision-sensitive. The OF population path assumes the DSS platform device already exists, which can fail depending on probe ordering.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_FB_OMAP2`. Runtime signals are proper DSS child-device population, successful helper-device registration, working DSI pad configuration on OMAP4, and reliable DSS reset without stuck display outputs.
