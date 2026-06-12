# Research: sources/linux/drivers/gpu/drm/msm/msm_fbdev.c

## Purpose
Implements the legacy fbdev compatibility layer for msm DRM using DRM fb_helper and msm GEM-backed framebuffers.

## Important APIs and Data Structures
The module parameter `fbdev` enables the compat layer. Public entry point is `msm_fbdev_driver_fbdev_probe()`, installed through `MSM_FBDEV_DRIVER_OPS` when configured. Local operations include `msm_fbdev_mmap()`, `msm_fbdev_fb_destroy()`, `msm_fbdev_fb_dirty()`, `msm_fb_ops`, and `msm_fbdev_helper_funcs`.

## Control Flow
Probe chooses a legacy DRM format from requested bpp/depth, aligns pitch with `align_pitch()`, allocates an msm framebuffer, pins its BO into the KMS VM for a physical/IOMMU address, installs fb_helper callbacks, fills `fb_info`, maps the BO into kernel virtual memory for `screen_buffer`, and records screen size and smem fields. Dirty callbacks forward valid damage clips to the framebuffer's dirty function. Destroy finalizes fb_helper, drops the vaddr, removes the framebuffer, and releases the DRM client.

## Dependencies
Depends on fbdev core, DRM fb_helper, DRM PRIME mmap, msm framebuffer helpers, msm GEM vaddr/IOVA helpers, and KMS VM state in `struct msm_drm_private`.

## Integration Points
The main DRM driver installs this through `MSM_FBDEV_DRIVER_OPS`. It consumes framebuffer allocation from `msm_fb.c` and GEM mapping from `msm_gem.c`, then exposes a legacy `/dev/fb*` interface over the DRM scanout buffer.

## Risks
Probe pins the BO for panic/console robustness; failure paths call `drm_framebuffer_remove()` but depend on framebuffer teardown to release related objects. `msm_fbdev_mmap()` uses PRIME mmap on the underlying BO. Dirty handling depends on the framebuffer dirty callback to propagate damage into atomic helpers. The `fbdev` module parameter exists but this file's probe path itself does not check it directly.

## Test and Build Signals
Build requires `CONFIG_DRM_MSM_KMS_FBDEV`. Runtime checks include fbcon creation, mmap of `/dev/fb*`, deferred sysmem ops damage updates, fbdev destruction during DRM unload, and fallback when stolen framebuffer allocation fails.
