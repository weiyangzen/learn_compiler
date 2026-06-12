# Research: sources/linux/drivers/gpu/drm/tegra/gem.c

## Purpose
`gem.c` implements Tegra DRM GEM buffer objects, including allocation, mmap, host1x pinning, IOMMU mapping, PRIME dma-buf export/import, dumb-buffer creation, and object destruction.

## Important APIs/data structures
Important public functions include `tegra_bo_create()`, `tegra_bo_create_with_handle()`, `tegra_bo_free_object()`, `tegra_bo_dumb_create()`, `__tegra_gem_mmap()`, `tegra_drm_mmap()`, `tegra_gem_prime_export()`, `tegra_gem_prime_import()`, and `tegra_gem_lookup()`. The core object is `struct tegra_bo`, which combines `struct drm_gem_object`, `struct host1x_bo`, SG tables, IOVA, CPU vaddr, dma-buf import state, DRM MM node, page array, IOMMU mapping size, and tiling metadata.

## Control flow
Allocation creates and initializes a GEM object, sets mmap offsets, and either allocates write-combined DMA memory or gets pages and maps them into the Tegra DRM IOMMU domain. Host1x pinning returns a `host1x_bo_mapping`; imported dma-bufs are attached and mapped through DMA-BUF, local buffers build or reuse SG tables, and explicitly IOMMU-mapped BOs return their existing IOVA. Destruction removes cached mappings, unmaps IOMMU state, detaches imports, frees memory, releases dma-buf references, and releases GEM state.

## Dependencies
This file depends on DRM GEM, DRM dumb buffers, DRM PRIME, DMA-BUF, Linux IOMMU APIs, DMA mapping, scatter-gather tables, vmap/vunmap, and host1x BO operations.

## Integration points
Framebuffer creation stores `tegra_bo` objects in DRM framebuffers. Plane prepare/cleanup pins BOs through host1x. Submit code can look up GEM handles as host1x BOs. PRIME integrates Tegra buffers with external devices and imported buffers. fbdev mmap and DRM mmap share the Tegra-specific mmap helper.

## Risks
The file has multiple ownership paths: local DMA allocation, local page-backed IOMMU allocation, imported DMA-API, and imported IOMMU. Cleanup must match allocation exactly. PRIME synchronization uses fixed DMA directions (`DMA_FROM_DEVICE`/`DMA_TO_DEVICE`) that assume display/engine usage patterns. In `tegra_bo_import()`, error paths around dma-buf attach/map/IOMMU map must avoid double puts or leaked attachments. Host1x pinning rejects discontiguous display use later in plane code, not at allocation time.

## Test/build signals
Signals include successful dumb buffer creation, mmap for both DMA and page-backed BOs, PRIME export/import round trips, host1x job pin/unpin without stale mapping logs, and IOMMU map/unmap success without "out of I/O virtual memory" or "failed to map buffer" errors.
