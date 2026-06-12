# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_gem.h

## Purpose
This header defines the Exynos GEM object type and declares GEM allocation, ioctl, mmap/lifecycle, dumb-buffer, and PRIME helper APIs.

## Important APIs/data structures
- `struct exynos_drm_gem` embeds `struct drm_gem_object` and stores buffer flags, size, DMA cookie, optional kernel virtual address, DMA address, DMA attributes, and imported SG table.
- `to_exynos_gem()` converts a DRM GEM object to Exynos GEM.
- `IS_NONCONTIG_BUFFER()` tests Exynos non-contiguous allocation flags.
- Public helpers include create/destroy, get/put, GEM ioctls, dumb create, free object, and PRIME helpers.

## Control flow
The only executable code is inline `exynos_drm_gem_put()`, which drops the DRM GEM object reference. Other behavior is implemented in `exynos_drm_gem.c`.

## Dependencies
It includes DRM GEM and Linux mm type headers, and relies on Exynos UAPI buffer flag definitions visible to implementation files.

## Integration points
Framebuffer, fbdev, IPP, and G2D code use this type to access DMA addresses and object sizes. The DRM driver uses declared functions in its driver ops and ioctl table.

## Risks
The object stores both native DMA allocation fields and imported SG-table fields; callers must respect ownership rules and not free imported memory as native memory. Direct access to `dma_addr` by consumers assumes validation has happened before use.

## Test/build signals
Compile coverage is broad across Exynos DRM. Runtime signals include correct GEM reference counting through `exynos_drm_gem_get()`/`put()` and correct memory ownership on native and imported objects.
