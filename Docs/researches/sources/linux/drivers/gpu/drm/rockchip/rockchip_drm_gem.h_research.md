# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_gem.h

## Purpose
`rockchip_drm_gem.h` defines the Rockchip GEM object layout and declares the local GEM APIs used by framebuffer, scanout, dumb-buffer, and PRIME paths.

## Important APIs/Data Structures
- `to_rockchip_obj()` converts a `drm_gem_object` to the containing `rockchip_gem_object`.
- `struct rockchip_gem_object` stores base GEM state, flags, CPU virtual address, device DMA/IOVA address, DMA attributes, and IOMMU backing resources.
- PRIME APIs include SG export/import and vmap/vunmap operations.
- Allocation and cleanup APIs include `rockchip_gem_create_object()` and `rockchip_gem_free_object()`.
- `rockchip_gem_dumb_create()` is the dumb-buffer creation callback entry point.

## Control Flow
The header does not implement logic, but it defines the object shape that scanout and memory-management code share. GEM creation fills either DMA or IOMMU fields, framebuffer/plane code reads `dma_addr` and object metadata for scanout, and DRM core calls the declared free/PRIME/mmap callbacks through the function table built in the implementation.

## Dependencies
- Requires DRM GEM, DMA-buf attachment, SG table, and `iosys_map` types to be available to users.
- The object embeds `drm_mm_node`, `page` arrays, and SG tables for IOMMU-backed memory.
- Complements the shared IOMMU state in `rockchip_drm_drv.h`.

## Integration Points
- Included by framebuffer creation, VOP/VOP2 plane programming, and GEM implementation.
- VOP/VOP2 convert framebuffer objects through `to_rockchip_obj()` and program hardware base addresses from `dma_addr`.
- PRIME declarations connect Rockchip buffers to dma-buf import/export across DRM devices.

## Risks
- The same struct must represent local DMA, local IOMMU, and imported dma-buf objects; code must use indicators such as `pages`, `import_attach`, and DMA attrs correctly.
- Any layout change must preserve assumptions in plane update paths that `dma_addr` is valid after framebuffer creation/import.
- `size` is used for IOMMU unmap length and must remain synchronized with the actual mapped length.

## Test/Build Signals
- Compile coverage comes from all listed Rockchip framebuffer, VOP, and VOP2 implementation files.
- Runtime validation requires both PRIME and dumb-buffer workflows to ensure the public declarations match actual object behavior.
- Scanout tests confirm that `dma_addr` and pitch/offset handling remain coherent with the object layout.
