# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_fb.c

## Purpose
This file implements Exynos framebuffer creation and mode-config setup. It validates GEM backing objects, creates DRM framebuffers from user handles or internal GEMs, exposes DMA addresses for scanout, and installs Exynos mode-config callbacks.

## Important APIs/data structures
- `exynos_drm_framebuffer_init()` creates a DRM framebuffer using one or more `struct exynos_drm_gem` objects.
- `exynos_user_fb_create()` is the mode-config `fb_create` callback for `ADDFB2` style user framebuffers.
- `exynos_drm_fb_dma_addr()` returns a plane DMA address plus framebuffer offset.
- `exynos_drm_mode_config_init()` sets mode-config size limits, atomic callbacks, commit tail, and normalized z-position.

## Control flow
User framebuffer creation looks up each GEM handle, checks each plane size against the GEM allocation, then calls `exynos_drm_framebuffer_init()`. Framebuffer initialization rejects non-contiguous GEM memory when no IOMMU mapping is available, stores the GEM objects in `fb->obj[]`, fills the DRM framebuffer structure, and registers it. Error paths drop any GEM references acquired before failure. The DMA address helper is used by display planes to program hardware start addresses.

## Dependencies
The file depends on DRM atomic helpers, framebuffer helpers, fourcc format information, GEM framebuffer helpers, Exynos UAPI flags, and local CRTC, driver, framebuffer, fbdev, and GEM headers.

## Integration points
`exynos_drm_drv.c` calls `exynos_drm_mode_config_init()` during master bind. FIMD plane update code calls `exynos_drm_fb_dma_addr()` for scanout. Fbdev emulation calls `exynos_drm_framebuffer_init()` for the kernel-created framebuffer.

## Risks
Framebuffer validation is tied to `info->num_planes` and `MAX_FB_BUFFER`; invalid formats with unexpected plane counts would be dangerous if DRM core did not constrain them. Without IOMMU, non-contiguous buffers are rejected for scanout. The plane-size check uses pitch, height, and offset, so arithmetic assumptions should remain consistent with DRM format info.

## Test/build signals
Build signals include mode-config and GEM helper APIs. Runtime signals include successful `ADDFB2`, rejection of undersized GEMs, correct behavior with/without IOMMU, atomic commits using normalized z-position, and valid DMA addresses programmed by display controllers.
