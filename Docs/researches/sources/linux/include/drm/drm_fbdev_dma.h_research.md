# Research: sources/linux/include/drm/drm_fbdev_dma.h

## Purpose
`drm_fbdev_dma.h` provides the fbdev probe hook macro for drivers whose fbdev emulation framebuffer is backed by GEM DMA helpers.

## Important APIs/Data Structures
When `CONFIG_DRM_FBDEV_EMULATION` is enabled, it declares `drm_fbdev_dma_driver_fbdev_probe()`. `DRM_FBDEV_DMA_DRIVER_OPS` expands to `.fbdev_probe = drm_fbdev_dma_driver_fbdev_probe`; otherwise it expands to `.fbdev_probe = NULL`.

## Control Flow
A DMA-backed driver can include the macro in `struct drm_driver` initialization. During fbdev setup, DRM core calls `fbdev_probe`, which allocates and initializes the fbdev backing framebuffer using DMA GEM conventions.

## Dependencies
The file only forward-declares `drm_fb_helper` and `drm_fb_helper_surface_size`. It conditionally depends on fbdev emulation configuration.

## Integration Points
It integrates with `drm_driver.fbdev_probe`, `drm_fb_helper`, and GEM DMA framebuffer allocation.

## Risks
The macro silently becomes NULL when fbdev emulation is disabled, so driver code must not assume fbdev setup always exists. It is specific to DMA helper memory assumptions.

## Test/Build Signals
Build both fbdev-enabled and disabled configurations. Runtime tests should verify fbdev creation, correct pitch/size, mmap or console writes, and clean teardown for DMA-backed drivers.
