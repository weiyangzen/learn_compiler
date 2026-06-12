# Research: sources/linux/arch/alpha/kernel/pci_iommu.c

## Purpose
This file implements Alpha's PCI DMA mapping layer. It decides when a device can use direct DMA, when it can use DAC addressing, and when it must allocate entries in a software-managed IOMMU arena. It also provides the architecture `dma_map_ops` instance used by the generic DMA API on Alpha PCI systems.

## Important APIs/Data Structures
`struct pci_iommu_arena` is the central allocator state: it owns the arena PTE array, DMA base, size, next search position, and lock. `iommu_arena_new_node()` and `iommu_arena_new()` create arenas during boot. `iommu_arena_alloc()`, `iommu_arena_free()`, `iommu_reserve()`, `iommu_bind()`, `iommu_release()`, and `iommu_unbind()` manage page-table slots explicitly.

The externally visible integration surface is `const struct dma_map_ops alpha_pci_ops`. Its callbacks are `alpha_pci_map_phys()`, `alpha_pci_unmap_phys()`, `alpha_pci_alloc_coherent()`, `alpha_pci_free_coherent()`, `alpha_pci_map_sg()`, `alpha_pci_unmap_sg()`, and `alpha_pci_supported()`. `size_for_memory()` is a boot-time sizing helper used by platform code when choosing window sizes.

## Control Flow
Single-buffer mapping flows through `alpha_pci_map_phys()`, which converts the generic `struct device` into a `struct pci_dev` via `alpha_gendev_to_pci()` and then calls `pci_map_single_1()`. That helper first checks whether the physical address fits within the hose's direct DMA window, then whether DAC can be used through `alpha_mv.pci_dac_offset`, and finally falls back to allocating IOMMU PTEs from the hose arena and filling them with `mk_iommu_pte()` entries.

Scatter-gather mapping first classifies adjacent segments in `sg_classify()`, then packs them in `sg_fill()`, combining direct, DAC, and arena-backed regions as needed. Unmap paths mirror the same decision tree and flush PCI TLB state through `alpha_mv.mv_pci_tbi()` when the machine vector requires it.

## Dependencies
The file depends on the Linux DMA API, scatterlist helpers, memblock boot allocation, page and SG primitives, and Alpha-specific machine-vector state from `alpha_mv`. It also relies on `pci_impl.h` definitions for hose-specific DMA windows and arenas.

## Integration Points
This code is the bridge between generic DMA callers and Alpha platform PCI controllers. It uses `alpha_mv.mv_pci_tbi` for hardware-specific invalidation, `alpha_mv.pci_dac_offset` for 64-bit DAC addressing, and per-hose arena state configured by board initialization code elsewhere in `arch/alpha`.

## Risks
The logic is stateful and highly platform-dependent. Arena allocation failures, stale TLB invalidation, or incorrect direct/DAC eligibility checks would corrupt DMA. SG merging is also subtle because segment boundaries, alignment, and device DMA masks all interact. Machines without `mv_pci_tbi` rely on narrower assumptions about direct mappings and cache/TLB behavior.

## Test/Build Signals
Build signals include the exported `alpha_pci_ops` symbol and the explicit `dma_map_ops` table shape. Runtime signals are indirect: successful PCI device DMA, coherent allocation, and SG I/O on Alpha platforms. Platform code that initializes hose arenas and TBI hooks is required for full execution coverage.
