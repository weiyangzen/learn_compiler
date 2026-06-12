# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_fbdev.c

## Purpose
This file implements fbdev emulation support for Exynos DRM. It allocates a GEM-backed framebuffer, exposes fbdev operations, wires mmap to GEM PRIME mmap, and fills `fb_info` for legacy framebuffer users.

## Important APIs/data structures
- `exynos_drm_fbdev_driver_fbdev_probe()` is the DRM fbdev probe hook exported through the driver ops macro.
- `exynos_drm_fb_ops` combines default fb helper operations with DMA-memory read/write/draw helpers plus custom mmap and destroy callbacks.
- `exynos_drm_fbdev_update()` fills `fb_info` fields, sets virtual framebuffer flags, and points `screen_buffer` at the GEM kernel mapping.

## Control flow
Fbdev probe builds a mode command from requested surface size, creates a write-combined GEM object with kernel mapping, creates a DRM framebuffer around it, installs helper funcs, then updates `fb_info`. Mmap obtains the first GEM object from the helper framebuffer and calls `drm_gem_prime_mmap()`. Destroy tears down the fb helper, removes the framebuffer, and releases the DRM client.

## Dependencies
The file depends on Linux fb APIs, DRM fb helper, GEM framebuffer helpers, PRIME, and Exynos GEM/framebuffer helpers. It requires GEM creation with `kvmap = true` so `screen_buffer` is valid.

## Integration points
The main DRM driver includes `EXYNOS_DRM_FBDEV_DRIVER_OPS`, which maps to this probe when fbdev emulation is enabled. The internal framebuffer path is shared with `exynos_drm_fb.c`.

## Risks
Fbdev assumes a single-plane legacy framebuffer and computes size as width times height times bytes-per-pixel from plane zero. If GEM creation succeeds but framebuffer init fails, cleanup must destroy the GEM object. The error path calls `drm_framebuffer_cleanup()` rather than full remove because the framebuffer was not fully handed to fbdev yet.

## Test/build signals
Build coverage requires `CONFIG_DRM_FBDEV_EMULATION`. Runtime signals include `/dev/fb*` creation, mmap of the fbdev buffer, valid console rendering, and cleanup on DRM client release.
