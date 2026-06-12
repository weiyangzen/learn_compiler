# Research: sources/linux/drivers/gpu/drm/armada/armada_fbdev.c

## Purpose
Provides DRM fbdev emulation allocation and teardown for Armada when `CONFIG_DRM_FBDEV_EMULATION` is enabled.

## Important APIs/Data Structures
- `armada_fbdev_driver_fbdev_probe()` allocates the fbdev framebuffer, GEM object, framebuffer wrapper, and `fb_info` fields.
- `armada_fbdev_fb_destroy()` tears down DRM fb helper state, framebuffer, and DRM client.
- `armada_fb_ops` combines default IOMEM fb ops and DRM fb helper ops.
- `armada_fbdev_helper_funcs` is assigned into `fbh->funcs`.

## Control Flow
The fbdev probe builds a `drm_mode_fb_cmd2` from requested surface dimensions and depth, computes Armada pitch, allocates a private GEM object, backs it from the linear allocator, maps it for CPU access, creates an Armada framebuffer, drops the allocation reference, and fills `fb_info` memory and helper metadata. Destroy finalizes the fb helper, destroys the framebuffer, and releases the DRM client.

## Dependencies
- Linux fb and module APIs.
- DRM fb helper, CRTC helper, FourCC, and print APIs.
- Armada CRTC, DRM, framebuffer, and GEM helpers.

## Integration Points
- Exposed through `ARMADA_FBDEV_DRIVER_OPS` in `armada_drm.h` and consumed by `armada_drm_driver`.
- Uses the same GEM linear allocator and framebuffer creation path as KMS userspace.

## Risks
- Fbdev memory must be linearly backed and CPU mapped; failures at either step abort setup.
- `info->fix.smem_start` uses `obj->phys_addr`, matching the driver’s non-DMA-helper memory model.
- The empty helper funcs structure relies on DRM fb helper defaults.

## Test/Build Signals
- Built only with `CONFIG_DRM_FBDEV_EMULATION`.
- Runtime signals include fbdev node creation, correct `screen_base`, `smem_start`, `smem_len`, and visible console scanout.
