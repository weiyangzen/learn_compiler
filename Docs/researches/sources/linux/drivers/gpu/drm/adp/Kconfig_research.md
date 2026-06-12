# Research: sources/linux/drivers/gpu/drm/adp/Kconfig

## Purpose

This Kconfig fragment defines `CONFIG_DRM_ADP`, the DRM driver option for pre-DCP Apple display controllers, specifically described for Apple Arm laptops with a touchbar.

## Important APIs/Data Structures

`DRM_ADP` is a tristate user-visible symbol. It selects the DRM helpers required by the ADP display-pipe and MIPI companion drivers: KMS helpers, bridge connector, display helper, KMS DMA helper, GEM DMA helper, panel bridge, videomode helpers, and MIPI DSI.

## Control Flow

Kconfig enables the ADP build only when DRM, device tree, and ARM64 are available, and when either `ARCH_APPLE` or `COMPILE_TEST` is set. If built as a module, the help text identifies the module name as `adpdrm`.

## Dependencies

Dependencies are `DRM && OF && ARM64` and `ARCH_APPLE || COMPILE_TEST`. Selected dependencies include `DRM_KMS_HELPER`, `DRM_BRIDGE_CONNECTOR`, `DRM_DISPLAY_HELPER`, `DRM_KMS_DMA_HELPER`, `DRM_GEM_DMA_HELPER`, `DRM_PANEL_BRIDGE`, `VIDEOMODE_HELPERS`, and `DRM_MIPI_DSI`.

## Integration Points

The DRM Makefile descends into `drivers/gpu/drm/adp/` when `CONFIG_DRM_ADP` is enabled. The ADP Makefile builds both the display-pipe DRM driver and the MIPI DSI host/bridge companion under this symbol.

## Risks

Because both ADP objects are enabled together, dependency gaps in either the core display pipe or MIPI side can break the full driver build. The architecture and OF dependencies are important because the implementation assumes platform devices, device-tree graph links, and Apple-specific compatible strings.

## Test/Build Signals

Expected signals are `adpdrm.o` and `adpdrm-mipi.o` compiling when `CONFIG_DRM_ADP=y/m`. `COMPILE_TEST` on ARM64 should provide non-Apple build coverage, while real runtime coverage requires matching `apple,h7-display-pipe` and `apple,h7-display-pipe-mipi` device-tree nodes.
