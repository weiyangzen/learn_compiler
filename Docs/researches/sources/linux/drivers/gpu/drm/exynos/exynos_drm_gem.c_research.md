# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_gem.c

## Purpose
This file implements Exynos GEM buffer allocation, handle creation, mmap, dumb buffers, GEM information ioctls, PRIME import/export helpers, and GEM object destruction.

## Important APIs/data structures
- `exynos_drm_gem_create()` validates flags and size, initializes a GEM object, and allocates DMA memory.
- `exynos_drm_gem_create_ioctl()`, `exynos_drm_gem_map_ioctl()`, and `exynos_drm_gem_get_ioctl()` implement userspace GEM operations.
- `exynos_drm_gem_get()` looks up an Exynos GEM by handle and returns a referenced object.
- `exynos_drm_gem_dumb_create()` creates scanout-friendly dumb buffers.
- PRIME helpers import dma-bufs, export SG tables, and create Exynos GEMs from SG tables.
- `exynos_drm_gem_object_funcs` connects DRM GEM lifecycle, mmap, and SG-table operations.

## Control flow
Creation validates flags against `EXYNOS_BO_MASK`, rounds size to a page, initializes the GEM object and mmap offset, normalizes non-contiguous flags when no IOMMU is present, and calls `dma_alloc_attrs()` using the shared DMA device. Buffer attributes select forced contiguous allocation, write-combine behavior, and optional kernel mapping. Handle creation transfers the allocation reference to the handle. Mmap handles imported dma-bufs separately; native objects set VM flags and page protections before `dma_mmap_attrs()`. Destruction frees native DMA memory or delegates imported objects to PRIME cleanup.

## Dependencies
The file depends on Linux dma-buf, shmem, DMA attributes, DRM dumb buffer helpers, PRIME, VMA manager, Exynos UAPI flags, and the shared DMA/IOMMU helpers in `exynos_drm_drv.h`.

## Integration points
Framebuffer creation, fbdev emulation, G2D, and IPP all consume Exynos GEM objects and DMA addresses. The DRM driver installs GEM create/map/get/dumb/PRIME hooks from this file. `exynos_drm_dma.c` determines the DMA device used here.

## Risks
The allocation path relies on `priv->dma_dev` being set before GEM creation; otherwise `to_dma_dev()` is invalid. No-IOMMU systems silently drop `EXYNOS_BO_NONCONTIG` after warning. PRIME import requires contiguous DMA mapping size, which may reject scatter-gather buffers not mapped contiguously. Cache attribute choices must match CPU/GPU/display coherency expectations.

## Test/build signals
Runtime signals include successful GEM create/map/get ioctls, dumb-buffer allocation under IOMMU and no-IOMMU configurations, mmap with cached/write-combined/noncached flags, PRIME import/export, and clean destruction without DMA leaks.
