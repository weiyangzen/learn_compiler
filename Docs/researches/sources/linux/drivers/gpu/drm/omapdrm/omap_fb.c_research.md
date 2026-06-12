# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_fb.c

## Purpose
This file implements OMAP DRM framebuffer creation, validation, dirty handling, GEM pin/unpin for scanout, scanout address calculation, tiled rotation support, NV12 UV addressing, dual-overlay split setup, and debugfs framebuffer description.

## Important APIs/Data Structures
Supported DRM formats are listed in `formats[]` and include RGB565, RGB4444/1555/888/8888 variants, NV12, YUYV, and UYVY. `struct omap_framebuffer` wraps `struct drm_framebuffer`, pin count, format info, per-plane DMA addresses, and a pin lock. Public APIs are `omap_framebuffer_create()`, `omap_framebuffer_init()`, `omap_framebuffer_pin()`, `omap_framebuffer_unpin()`, `omap_framebuffer_update_scanout()`, `omap_framebuffer_supports_rotation()`, and optional `omap_framebuffer_describe()`.

## Control Flow
DRM fb creation looks up GEM handles, then initializes an OMAP framebuffer after checking supported format, two-plane pitch equality, pitch alignment to bytes per pixel, and GEM object size versus pitch/height/offset. Pinning pins each GEM object once and caches DMA addresses with a reference count; unpin decrements and releases when the count reaches zero. Scanout update populates `omap_overlay_info` from plane state, handles rotated width/height, computes linear or TILER rotated DMA addresses, converts TILER stride to pixels, handles NV12 UV plane address, and optionally splits the left/right halves for dual-overlay use. Dirty handling flushes all CRTCs to support manual-update displays.

## Dependencies
It depends on DRM framebuffer/GEM/fourcc/blend/modeset helpers, DMA direction constants, `omap_dmm_tiler.h`, `omap_drv.h`, OMAP GEM pin/flags/rotation helpers, and OMAP CRTC flush.

## Integration Points
`omap_drv.c` exposes `omap_framebuffer_create()` as the mode config framebuffer creation hook. Plane code consumes `omap_framebuffer_update_scanout()` to program DISPC overlays. fbdev uses `omap_framebuffer_init()` for its backing framebuffer. Debugfs uses `omap_framebuffer_describe()`.

## Risks
A likely indexing issue exists in debug description: the offset print uses `fb->offsets[n]` instead of `fb->offsets[i]`. Rotation is ignored for non-tiled buffers except 0 degrees. The code assumes no supported format has more than two planes and that two-plane formats use equal pitches. Dual-overlay split uses linear address helpers for the right half and includes special even-width handling for YUV. TILER units differ from pixels for YUV422, requiring careful x/width conversion.

## Test/Build Signals
Build signals include successful DRM framebuffer and OMAP GEM integration. Runtime signals include framebuffer creation rejecting invalid formats/pitches/sizes, pin/unpin reference counts staying balanced, correct rotated tiled scanout, correct NV12 UV scanout, dual-overlay split correctness, dirty updates refreshing manual displays, and debugfs framebuffer output.
