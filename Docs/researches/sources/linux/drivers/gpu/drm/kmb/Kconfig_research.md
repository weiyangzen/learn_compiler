# Research: sources/linux/drivers/gpu/drm/kmb/Kconfig

## Purpose
This Kconfig entry controls whether the Intel Keem Bay display DRM driver is built. It exposes `DRM_KMB_DISPLAY` as a tristate option for the Keem Bay SoC display block.

## Important APIs/Data Structures
The key symbol is `DRM_KMB_DISPLAY`. It depends on `DRM`, `OF`, and `COMMON_CLK`, selects `DRM_KMS_HELPER`, `DRM_GEM_DMA_HELPER`, `DRM_MIPI_DSI`, and `DRM_PANEL_BRIDGE`, and defaults to `y` when `ARCH_KEEMBAY` is enabled.

## Control Flow
Kconfig dependency resolution determines whether the driver is unavailable, built in, or built as a module. Selected helper symbols pull in the DRM KMS, DMA GEM, MIPI DSI, and panel bridge support required by the source files.

## Dependencies
The source tree expects device tree support, common clocks, DRM core, DRM KMS helpers, GEM DMA helpers, MIPI DSI helpers, and panel bridge helpers.

## Integration Points
The symbol feeds `sources/linux/drivers/gpu/drm/kmb/Makefile`, which builds `kmb-drm.o` from the KMB driver objects when enabled.

## Risks
Missing selects would surface as unresolved symbols for DRM helper, MIPI DSI, or panel bridge APIs. The default-on behavior for `ARCH_KEEMBAY` increases build exposure on that architecture.

## Test/Build Signals
Configuration tests should verify `CONFIG_DRM_KMB_DISPLAY=y/m` builds the KMB objects and that disabling dependencies hides or disables the option.
