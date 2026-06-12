# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_gem.c

## Purpose
`rockchip_drm_gem.c` implements Rockchip GEM object allocation, mapping, PRIME import/export, dumb-buffer creation, and mmap/vmap behavior. It supports two memory models: IOMMU-backed page allocations mapped into a DRM-managed IOVA space, and contiguous DMA allocations when no IOMMU domain is present.

## Important APIs/Data Structures
- `rockchip_gem_object` is the core object, wrapping `drm_gem_object` with DMA address, optional kernel virtual address, DMA attributes, IOMMU pages/SG table, and `drm_mm_node`.
- `rockchip_gem_object_funcs` wires GEM object free, PRIME SG export, PRIME vmap/vunmap, mmap, and DMA GEM VM ops into DRM core.
- `rockchip_gem_create_object()` allocates a rounded-up GEM object and backs it with IOMMU pages or DMA memory.
- `rockchip_gem_dumb_create()` sizes dumb buffers with 64-byte pitch alignment and creates a userspace GEM handle.
- `rockchip_gem_prime_get_sg_table()` and `rockchip_gem_prime_import_sg_table()` implement dma-buf import/export for both memory models.

## Control Flow
Local allocation starts with `rockchip_gem_create_object()`, which allocates the GEM wrapper, then calls `rockchip_gem_alloc_buf()`. If `rockchip_drm_private.domain` exists, pages are collected, converted to an SG table, synchronized for device access, inserted into `private->mm`, and mapped with `iommu_map_sgtable()`. Without a domain, the driver allocates DMA memory with write-combine attributes and optionally suppresses kernel mapping.

Freeing reverses the path. Imported dma-bufs are unmapped from the IOMMU or DMA API and destroyed with `drm_prime_gem_destroy()`. Locally allocated objects release IOMMU mappings/pages or free DMA memory before releasing the GEM base object. mmap resets the fake DRM offset and maps either page arrays or DMA memory into userspace.

## Dependencies
- Uses DRM GEM, dumb-buffer, PRIME, fb-helper, VMA manager, and DMA helper APIs.
- Uses Linux IOMMU, dma-buf, DMA mapping, SG table, page, and vmap APIs.
- Depends on `rockchip_drm_private` from `rockchip_drm_drv.h` for IOMMU domain and IOVA allocator state.

## Integration Points
- Framebuffer creation stores GEM objects that VOP/VOP2 plane update code later converts with `to_rockchip_obj()` to fetch `dma_addr`.
- The main DRM driver supplies `.dumb_create` via `rockchip_gem_dumb_create()` and PRIME callbacks through this file's exports.
- Device attach/init helpers from the broader Rockchip DRM driver determine whether scanout devices share the same IOMMU mapping.

## Risks
- IOMMU mapping relies on `drm_mm` allocation size matching the mapped SG size; partial `iommu_map_sgtable()` results are treated as `-ENOMEM` and must remove the node.
- `rockchip_gem_free_iommu()` calls `vunmap(rk_obj->kvaddr)` unconditionally for page-backed allocations; the current allocation paths set `kvaddr` only when requested, so callers must preserve the expected allocation/free pairing.
- Imported DMA buffers without IOMMU must be physically contiguous; otherwise import fails.
- Cache coherency is handled by faking DMA addresses in the SG table and synchronizing for device access, so architecture-specific cache behavior is a key validation point.

## Test/Build Signals
- Build should catch DRM GEM object function signature changes and DMA/IOMMU API drift.
- Runtime tests should cover dumb buffer creation, mmap, PRIME export/import, AFBC and linear scanout, IOMMU-enabled devices, and non-IOMMU contiguous DMA systems.
- Error-path tests are important for out-of-IOVA, failed SG creation, failed dma-map, failed vmap, and handle-creation failures.
