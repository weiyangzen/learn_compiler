# Research: sources/linux/drivers/media/platform/ti/omap3isp/Makefile

## Purpose
Builds the OMAP3 ISP media driver as a composite object and wires debug configuration into compiler flags.

## Important APIs/data structures
- `ccflags-$(CONFIG_VIDEO_OMAP3_DEBUG) += -DDEBUG` enables debug code paths when selected.
- `omap3-isp-objs` lists all component objects linked into the driver: core ISP, video nodes, CSI PHY/CSI2/CCP2, CCDC, preview, resizer, statistics, H3A AEWB/AF, and histogram.
- `obj-$(CONFIG_VIDEO_OMAP3) += omap3-isp.o` gates the final object on Kconfig.

## Control flow
- Kbuild expands the object list into a single `omap3-isp.o` module or built-in unit when `VIDEO_OMAP3` is enabled.
- Debug config only changes compile flags and does not alter object selection.

## Dependencies
Depends on Kbuild and the local source files listed in `omap3-isp-objs`. The object list must match available source files and symbols expected by the core driver.

## Integration points
Pairs with `Kconfig`. The core `isp.c` calls initialization, registration, ISR, and cleanup functions implemented by the listed component objects, so missing entries would become unresolved symbols.

## Risks
Adding a new ISP submodule requires updating this list or it will not link. Removing or renaming an object without updating the list breaks builds. Debug flag scope applies to every object in this directory through `ccflags`.

## Test/build signals
`make ... CONFIG_VIDEO_OMAP3=m` should compile every listed object and link `omap3-isp.o`. Enabling `CONFIG_VIDEO_OMAP3_DEBUG` should show `-DDEBUG` in verbose builds.
