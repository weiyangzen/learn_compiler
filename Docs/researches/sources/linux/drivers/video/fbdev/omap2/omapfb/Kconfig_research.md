# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/Kconfig

## Purpose
This file defines the OMAP2+ framebuffer menu and core configuration symbols. It enables the legacy OMAP2 fbdev driver, debug support, framebuffer count, VRFB support, DSS subconfiguration, and display-driver subconfiguration.

## Important APIs/Data Structures
Important symbols include `OMAP2_VRFB`, `FB_OMAP2`, `FB_OMAP2_DEBUG_SUPPORT`, and `FB_OMAP2_NUM_FBS`. `FB_OMAP2` is a tristate gated by `FB`, `DRM_OMAP = n`, and `GPIOLIB`, and it selects `FB_OMAP2_DSS` and `FB_IOMEM_HELPERS`. `FB_OMAP2_NUM_FBS` ranges from 1 to 10 and defaults to 3.

## Control Flow
When `FB_OMAP2` is selected, Kconfig exposes debug support, framebuffer count, and sources the DSS and display-driver Kconfig files. VRFB is selected for OMAP2/OMAP3 architectures.

## Dependencies
The file depends on fbdev core, absence of the OMAP DRM driver, GPIO support, and architecture symbols. It also delegates to `omapfb/dss/Kconfig` and `omapfb/displays/Kconfig`.

## Integration Points
The Makefile in the same directory compiles `omap2fb.o`, DSS, display drivers, and VRFB according to these symbols. Display connector/panel Kconfigs depend on `FB_OMAP2_DSS`, which this menu selects through `FB_OMAP2`.

## Risks
The explicit `DRM_OMAP = n` avoids driver conflicts but prevents coexistence with the newer DRM stack. Compile-test configurations can expose old fbdev code to API drift. Selecting DSS from fbdev couples panel drivers to the legacy OMAPDSS APIs.

## Test/Build Signals
Configuration should show the OMAP2+ framebuffer menu, optional debug support, and framebuffer count. A build with `CONFIG_FB_OMAP2=m/y` should produce `omap2fb` objects and include DSS/display subdirectories.
