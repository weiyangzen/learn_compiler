# Research: sources/linux/arch/powerpc/kernel/dma-iommu.c

## Purpose
Provides PowerPC DMA mapping helpers for IOMMU-backed devices and optional direct-DMA bypass decisions when platform limits permit.

## Important APIs/data structures
- Direct-map decision helpers: `arch_dma_map_phys_direct()`, `arch_dma_unmap_phys_direct()`, `arch_dma_map_sg_direct()`, `arch_dma_unmap_sg_direct()`, `arch_dma_alloc_direct()`, and `arch_dma_free_direct()`.
- IOMMU-backed ops: `dma_iommu_alloc_coherent()`, `dma_iommu_free_coherent()`, `dma_iommu_map_phys()`, `dma_iommu_unmap_phys()`, `dma_iommu_map_sg()`, `dma_iommu_unmap_sg()`.
- Capability queries: `dma_iommu_dma_supported()` and `dma_iommu_get_required_mask()`.
- Exported `const struct dma_map_ops dma_iommu_ops`.

## Control flow
- When `CONFIG_ARCH_HAS_DMA_MAP_DIRECT` is enabled, the direct helpers check `dev->bus_dma_limit` and address ranges to decide if existing RAM mappings can be used without IOMMU translations.
- `dma_iommu_dma_supported()` first tries PCI bypass support through PHB controller ops; if that succeeds it sets `dev->dma_ops_bypass`.
- Otherwise it validates that an IOMMU table exists and that the table offset fits inside the device DMA mask.
- `dma_iommu_get_required_mask()` prefers a bypass mask for PCI devices when available, otherwise computes the mask from the IOMMU table geometry.

## Dependencies
- Depends on generic DMA-direct helpers, PCI detection, and PowerPC IOMMU helpers such as `get_iommu_table_base()`, `iommu_map_phys()`, and `ppc_iommu_map_sg()`.

## Integration points
- Supplies `dma_iommu_ops` to platform DMA setup code.
- Interacts with PHB-specific `iommu_bypass_supported` callbacks and per-device `dma_ops_bypass` state.

## Risks
- Bypass decisions are platform- and mask-sensitive; incorrect direct-map classification can produce DMA outside the bus-visible aperture.
- The required-mask computation assumes stable IOMMU table geometry and page shift values.

## Test/build signals
- Build signal is successful compilation with or without `CONFIG_ARCH_HAS_DMA_MAP_DIRECT`.
- Runtime signals include correct coherent allocation, SG mapping, and expected fallback between bypass and translated DMA paths.
