# Research: sources/linux/kernel/dma/mapping.c

## Purpose
`mapping.c` is the generic DMA mapping API dispatcher. It presents the exported `dma_*` interfaces used by drivers and routes each operation to the correct backend: direct DMA, IOMMU DMA, architecture-specific direct hooks, device coherent memory, or a device's `struct dma_map_ops`.

## Important APIs/Data Structures
- `struct dma_devres` records devres-managed coherent allocations for `dmam_alloc_attrs()` and `dmam_free_coherent()`.
- `dma_map_phys()`, `dma_map_page_attrs()`, `dma_unmap_phys()`, and `dma_unmap_page_attrs()` implement physical/page streaming maps and unmaps.
- `dma_map_sg_attrs()`, `dma_map_sgtable()`, and `dma_unmap_sg_attrs()` handle scatterlist mappings.
- `dma_alloc_attrs()` and `dma_free_attrs()` allocate and free coherent DMA buffers.
- `dma_alloc_pages()`, `dma_free_pages()`, `dma_alloc_noncontiguous()`, `dma_free_noncontiguous()`, and the vmap/mmap helpers expose page and non-contiguous allocation variants.
- `dma_set_mask()`, `dma_set_coherent_mask()`, `dma_get_required_mask()`, `dma_addressing_limited()`, `dma_max_mapping_size()`, `dma_opt_mapping_size()`, and `dma_get_merge_boundary()` provide capability and sizing decisions.
- `dma_default_coherent` is conditionally defined for architectures with DMA sync hooks.

## Control Flow
Most public APIs begin by validating direction, masks, attributes, or GFP constraints, then choose a backend through `get_dma_ops()`, `use_dma_iommu()`, `dma_alloc_direct()`, or `dma_map_direct()`. Direct mappings call `dma_direct_*`; IOMMU mappings call `iommu_dma_*`; otherwise the operation is delegated to `ops`. Successful streaming maps also invoke KMSAN handling, tracepoints, and DMA API debug hooks. Allocation paths first try per-device coherent memory, sanitize GFP flags, allocate through the selected backend, and emit trace/debug events. Mask changes update device mask fields and recompute whether sync/unmap operations can be skipped.

## Dependencies
- DMA core headers: `linux/dma-map-ops.h`, `linux/dma-direct.h` through `"direct.h"`, and `linux/iommu-dma.h`.
- Debug and tracing support via `"debug.h"` and `trace/events/dma.h`.
- Architecture hooks such as `arch_dma_map_phys_direct()`, `arch_dma_alloc_direct()`, `arch_dma_set_mask()`, and DMA sync helpers.
- Memory-management helpers for pages, vmalloc, scatterlists, GFP flags, and device coherent pools.
- Optional behavior depends on `CONFIG_DMA_OPS_BYPASS`, `CONFIG_DMA_NEED_SYNC`, `CONFIG_MMU`, `CONFIG_ARCH_HAS_DMA_WRITE_COMBINE`, and `CONFIG_DMA_API_DEBUG`.

## Integration Points
- This file is the central integration layer between driver-facing DMA APIs and lower-level direct, IOMMU, and arch-specific implementations.
- DMA API debug and trace events use this layer to observe all generic map, unmap, sync, allocation, and free operations.
- Device model integration appears through devres-managed allocations and per-device coherent memory.
- KMSAN integration marks DMA memory initialized or checks DMA-to-device exposure.

## Risks
- Backend selection is subtle: a wrong direct/IOMMU/ops decision can cause invalid device addresses, missed cache maintenance, or unnecessary bounce buffering.
- Several APIs depend on correct driver ownership discipline; for example, scatterlist unmap must use original `nents`, not returned mapped entries.
- Coherent free paths warn in IRQ-disabled context because some backends may sleep or call `vunmap()`.
- Attributes such as `DMA_ATTR_MMIO`, `DMA_ATTR_REQUIRE_COHERENT`, `DMA_ATTR_SKIP_CPU_SYNC`, and confidential-computing shared mappings alter safety-critical behavior.
- Non-contiguous allocation exposes different semantics for IOMMU-backed versus single-page fallback implementations.

## Test/Build Signals
- Build coverage depends on DMA, IOMMU, MMU, DMA API debug, and architecture DMA configuration.
- Runtime signals include DMA tracepoints, DMA API debug reports, KMSAN diagnostics, and warnings on invalid masks, directions, GFP flags, or unsupported attributes.
- Useful tests exercise direct DMA, IOMMU DMA, scatterlist map/unmap, coherent mmap, non-contiguous allocations, mask setting, and sync skipping on coherent and non-coherent devices.
