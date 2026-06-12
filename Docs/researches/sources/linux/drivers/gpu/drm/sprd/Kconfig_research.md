# Research: sources/linux/drivers/gpu/drm/sprd/Kconfig

## Purpose
Defines the `DRM_SPRD` configuration option for Unisoc/Spreadtrum SoC display support.

## Important APIs/data structures
The single symbol `DRM_SPRD` selects GEM DMA helpers, KMS helpers, DRM MIPI DSI support, and videomode helpers.

## Control flow
Enabling the symbol causes Kbuild to build the combined `sprd-drm` object containing the master DRM driver, DPU, DSI host, and PLL code.

## Dependencies
Requires `ARCH_SPRD` or `COMPILE_TEST`, plus DRM and OF.

## Integration points
Connects to `sprd/Makefile` and the platform drivers registered by `sprd_drm.c`.

## Risks
The option is broad: enabling it compiles both display controller and DSI host pieces together. Hardware support depends on DT nodes matching the component drivers.

## Test/build signals
Build validation is successful compilation of `sprd-drm.o` and registration paths under `CONFIG_DRM_SPRD`.
