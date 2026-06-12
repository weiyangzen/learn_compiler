# Research: sources/linux/drivers/gpu/drm/drm_fbdev_ttm.c

## Purpose
This file implements fbdev emulation for DRM drivers whose client buffers may be TTM-managed and movable. It always exposes a system-memory shadow buffer to fbdev and blits damaged regions into the real DRM client buffer under serialization.

## Important APIs/Data Structures
- `drm_fbdev_ttm_driver_fbdev_probe()` is the exported `fbdev_probe` implementation.
- `drm_fbdev_ttm_fb_ops` exposes generated deferred sysmem fbdev operations plus DRM fb helper default ops.
- `drm_fbdev_ttm_helper_funcs.fb_dirty` blits shadow damage and forwards framebuffer dirty notifications.
- `drm_fbdev_ttm_damage_blit()` maps the DRM client buffer locally, copies the damaged clip, and unmaps it.
- Key structures are `struct drm_fb_helper`, `struct drm_client_buffer`, `struct fb_info`, `struct drm_clip_rect`, and `struct iosys_map`.

## Control Flow
Probe creates a dumb DRM client buffer for the requested legacy format, stores the framebuffer and helper callbacks, allocates a `vzalloc()` shadow buffer sized to the GEM object, fills fbdev info, assigns fb_ops, sets `FBINFO_VIRTFB | FBINFO_READS_FAST`, configures deferred I/O, and initializes fb deferred I/O.

Writes from fbdev land in the shadow buffer. Deferred I/O or generated fbops damage eventually calls `fb_dirty`, which validates the clip, maps the real client buffer with `drm_client_buffer_vmap_local()`, copies the clip from shadow memory into the mapped destination, unmaps, and calls `fb->funcs->dirty()` when present. The copy path handles sub-byte formats by converting clip pixel spans into byte spans.

Destroy cleans deferred I/O, finalizes the fb helper, frees the shadow buffer, deletes the client buffer, and releases the DRM client.

## Dependencies
The file depends on DRM fb helper core, DRM client buffers, GEM object sizing, fbdev deferred I/O, generated sysmem fb_ops, Linux `vmalloc`, and format bpp helpers. It includes DRM CRTC helper and driver headers for integration with TTM-capable drivers, but the actual buffer access goes through generic DRM client-buffer mapping APIs.

## Integration Points
TTM-based DRM drivers can use this probe as their fbdev backend. The shadow model integrates with `drm_fb_helper_deferred_io()`, `drm_fb_helper_damage_range()`, `drm_fb_helper_damage_area()`, and optional framebuffer `dirty` callbacks. Local vmap/unmap integration lets TTM pin or map the BO only for the duration of damage flushing.

## Risks
Because the real buffer may move, damage flushing must serialize with fbdev modeset operations using `fb_helper->lock` and map the client buffer locally for each flush. Failing to free the shadow buffer on errors would leak memory, so all probe error paths unwind explicitly. The blit path needs exact byte-span handling for sub-byte formats. If `drm_client_buffer_vmap_local()` fails, damage is not propagated and the helper returns the error.

## Test/Build Signals
Build signals include TTM fbdev helper support, DRM fb helper, and fb deferred-I/O. Runtime signals include fbdev writes appearing in the real TTM buffer after deferred damage, successful repeated local vmap/unmap during damage, correct sub-byte format copying, dirty callback forwarding, and clean shadow/client-buffer cleanup on unregister.
