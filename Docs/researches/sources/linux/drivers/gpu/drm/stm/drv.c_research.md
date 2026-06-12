# Research: sources/linux/drivers/gpu/drm/stm/drv.c

## Purpose
`drv.c` is the core STM32 DRM platform driver. It allocates and registers the DRM device, initializes mode configuration, delegates display-controller setup to LTDC, provides GEM DMA/fbdev operations, and handles system/runtime power management.

## Important APIs/Data Structures
The main objects are `drv_driver` (`struct drm_driver`), `drv_mode_config_funcs`, and platform driver `stm_drm_platform_driver`. `stm_gem_dma_dumb_create()` aligns dumb-buffer pitch to 128 bytes and height to 4 lines before using `drm_gem_dma_dumb_create_internal()`. `stm_drm_plat_data` and `stm_drm_plat_data_mp25` provide pad frequency limits to LTDC via OF match data.

## Control Flow
Probe removes conflicting firmware framebuffers, sets a 32-bit coherent DMA mask, allocates a DRM device, and calls `drv_load()`. `drv_load()` allocates `struct ltdc_device`, initializes mode config limits, calls `ltdc_load()`, resets mode config, initializes polling, and stores driver data. Registration then calls `drm_dev_register()` and sets up a default RGB565 client. Remove unregisters DRM, calls `drv_unload()`, and drops the DRM reference. Suspend uses `drm_atomic_helper_suspend()`, stores the atomic state in `ltdc_device`, and forces runtime suspend; resume reverses that sequence.

## Dependencies
The file depends on DRM core, atomic helpers, fbdev DMA helpers, GEM DMA helpers, aperture helpers, platform devices, DMA mapping, and runtime PM. It depends directly on `ltdc.h` for LTDC lifecycle functions and private state.

## Integration Points
This is the entry point for device-tree compatibles `"st,stm32-ltdc"`, `"st,stm32mp251-ltdc"`, and `"st,stm32mp255-ltdc"`. It integrates LTDC with DRM's KMS mode configuration, client setup, vblank, and suspend/resume paths.

## Risks
The driver assumes LTDC load fully creates CRTCs, planes, and encoders before registration. Dumb-buffer alignment changes user allocation dimensions, which is required for hardware but can surprise callers if they assume exact requested pitch/height. Runtime PM errors during resume need careful handling because failed atomic resume re-suspends the device.

## Test/Build Signals
Build with `CONFIG_DRM_STM` should link `drv.c` and `ltdc.c` into `stm-drm`. Runtime signals include successful DRM registration, fbdev/client setup with RGB565, clean suspend/resume cycles, and absence of conflicting-framebuffer removal errors.
