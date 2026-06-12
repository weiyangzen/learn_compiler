# Research: sources/linux/drivers/gpu/drm/stm/Makefile

## Purpose
This Makefile maps STM DRM Kconfig symbols to kernel objects. It builds the core `stm-drm` module from the platform DRM driver and LTDC controller, and conditionally builds the DSI and LVDS bridge modules.

## Important APIs/Data Structures
`stm-drm-y` contains `drv.o` and `ltdc.o`. `obj-$(CONFIG_DRM_STM_DSI)` adds `dw_mipi_dsi-stm.o`, `obj-$(CONFIG_DRM_STM_LVDS)` adds `lvds.o`, and `obj-$(CONFIG_DRM_STM)` adds `stm-drm.o`.

## Control Flow
Kbuild first expands `stm-drm-y` into the composite module or built-in object for `CONFIG_DRM_STM`. Optional bridge objects are compiled as their own modules or built-ins based on their symbols.

## Dependencies
The Makefile depends on Kconfig symbols declared in the adjacent `Kconfig`. The objects themselves depend on DRM core, common clock, regmap, platform device, and bridge subsystems selected by Kconfig.

## Integration Points
The output module names are part of user-visible module loading: the core driver is `stm-drm`, while DSI and LVDS are separate objects controlled by their specific symbols.

## Risks
Because `drv.o` and `ltdc.o` are linked together, unresolved LTDC symbols would break the core STM DRM build. Optional bridges are separate, so missing optional dependencies should be isolated to their selected modules.

## Test/Build Signals
Build tests should verify all combinations: core only, core plus DSI, core plus LVDS, and all three. A successful build should produce `stm-drm.o` from `drv.o`/`ltdc.o` and optional standalone bridge objects.
