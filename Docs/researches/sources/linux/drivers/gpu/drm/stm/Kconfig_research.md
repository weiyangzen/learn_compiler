# Research: sources/linux/drivers/gpu/drm/stm/Kconfig

## Purpose
This Kconfig file declares the STMicroelectronics STM DRM options: the core STM32 LTDC DRM driver and optional Synopsys MIPI DSI and STM LVDS support.

## Important APIs/Data Structures
The primary symbol is `DRM_STM`, a tristate depending on DRM, STM32 architecture or compile-test coverage, and common clock support. It selects DRM client setup, KMS helper, DMA GEM helpers, panel bridge support, videomode helpers, and framebuffer unmapped-area support when applicable. `DRM_STM_DSI` depends on `DRM_STM` and selects `DRM_DW_MIPI_DSI`. `DRM_STM_LVDS` depends on `DRM_STM`.

## Control Flow
Configuration starts with enabling `DRM_STM`, which builds the LTDC platform DRM driver. Enabling DSI adds the STM wrapper around the DesignWare MIPI DSI bridge. Enabling LVDS adds the STM LVDS bridge module. The symbols flow into `Makefile` object selection.

## Dependencies
The file depends on the kernel DRM/KMS subsystem, common clock framework, optional framebuffer infrastructure, and board architecture support. DSI additionally depends on the generic DesignWare MIPI DSI DRM bridge.

## Integration Points
These symbols control whether `drv.c`/`ltdc.c`, `dw_mipi_dsi-stm.c`, and `lvds.c` are compiled. Device-tree compatibles in those files must match enabled drivers for runtime probing.

## Risks
The optional bridge drivers depend on the core `DRM_STM`, so systems using only an STM DSI/LVDS bridge still need the LTDC DRM option selected. Build coverage through `COMPILE_TEST` can expose missing generic dependencies on non-STM platforms.

## Test/Build Signals
Expected build signals are successful `CONFIG_DRM_STM=m/y`, optional `CONFIG_DRM_STM_DSI`, and optional `CONFIG_DRM_STM_LVDS` builds. Runtime probe should produce an `stm-drm` core device and optional DSI/LVDS bridge devices when matching device-tree nodes exist.
