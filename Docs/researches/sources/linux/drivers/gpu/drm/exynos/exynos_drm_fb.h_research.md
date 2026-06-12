# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_fb.h

## Purpose
This header exposes framebuffer helper functions for Exynos DRM internals. It bridges GEM allocations, framebuffer creation, DMA address lookup, and mode-config initialization.

## Important APIs/data structures
- `exynos_drm_framebuffer_init()` creates a DRM framebuffer from an array of Exynos GEM objects.
- `exynos_drm_fb_dma_addr()` returns the DMA address for a framebuffer plane.
- `exynos_drm_mode_config_init()` installs Exynos mode-config callbacks and limits.

## Control flow
The header has declarations only. Callers create internal framebuffers by passing format info, mode command, and GEM object array. Display controllers retrieve DMA addresses during plane programming.

## Dependencies
It includes `exynos_drm_gem.h` so the framebuffer API can take `struct exynos_drm_gem **`. The declarations rely on DRM framebuffer and mode-setting types visible through included DRM headers.

## Integration points
Used by framebuffer implementation, fbdev emulation, display plane programming, and master DRM setup. It is the local contract between GEM-backed memory and KMS scanout.

## Risks
The API assumes callers pass a count that matches the format plane count and an array bounded by `MAX_FB_BUFFER`. Incorrect usage can leave framebuffer objects with missing or invalid GEM references.

## Test/build signals
Compile signals come from fb, fbdev, and display controller users. Runtime signals are successful framebuffer creation and correct scanout DMA address calculation.
