# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_fbdev.c

## Purpose
This file implements legacy fbdev emulation for omapdrm. It allocates a scanout GEM buffer/framebuffer for fbcon, wires fb_ops, supports deferred I/O with write-combined mmap, and optionally uses DMM ywrap scrolling.

## Important APIs/Data Structures
`struct omap_fbdev` stores the DRM device, ywrap enable state, and work item for deferred DMM roll. Public APIs are `omap_fbdev_driver_fbdev_probe()` and `omap_fbdev_setup()`. Important helpers include `pan_worker()`, `omap_fbdev_pan_display()`, `omap_fbdev_fb_mmap()`, `omap_fbdev_fb_destroy()`, `omap_fbdev_dirty()`, and local `fb_ops`/`drm_fb_helper_funcs`.

## Control Flow
Setup allocates managed fbdev state, stores it in `priv->fbdev`, initializes pan work, and calls `drm_client_setup()`. fbdev probe forces 32 bpp/24 depth, computes pitch, page-aligns pitch if DMM ywrap is enabled, allocates a scanout/write-combined GEM BO, initializes an OMAP framebuffer, pins the BO to get DMA address, fills fb_info, sets screen buffer/size/smem fields, enables deferred I/O, and advertises ywrap if available. Pan display uses DMM roll directly if sleeping is allowed or queues it to the driver's ordered workqueue; otherwise it falls back to DRM fb helper panning. Destroy cleans deferred I/O, helper state, pinned BO, framebuffer, and client.

## Dependencies
It depends on Linux fbdev APIs, DRM client/fb helper/GEM framebuffer utilities, `omap_drv.h`, OMAP GEM allocation/pin/roll/vaddr helpers, and `omap_fbdev.h`.

## Integration Points
`omap_drv.c` calls `omap_fbdev_setup()` after DRM device registration and includes fbdev driver ops through `OMAP_FBDEV_DRIVER_OPS`. The framebuffer path uses `omap_framebuffer_init()`, and dirty callbacks feed CRTC flushes through framebuffer dirty handling.

## Risks
The fbdev BO remains pinned for mmap/fbcon use, which is acknowledged as not ideal. Ywrap depends on DMM availability and page-aligned pitch; roll is queued when called in atomic context. `get_fb()` filters by `fix.id` matching `MODULE_NAME`, so unexpected fb_info state falls back to generic panning. Error paths rely on framebuffer removal to drop BO refs after successful fb init.

## Test/Build Signals
Build signals include compilation with `CONFIG_DRM_FBDEV_EMULATION`; the header provides stubs otherwise. Runtime signals include fbcon appearing, deferred I/O damage refreshing display, write-combined mmap working, ywrap scrolling enabled only when DMM is available and module parameter allows it, and clean fbdev destroy.
