# Research: sources/linux/arch/sparc/mm/iommu.c

## Purpose
Provides the SPARC32 SBUS IOMMU DMA-mapping backend. It initializes the IOMMU hardware and translation table, allocates DVMA space with page-color awareness, maintains IOMMU page-table entries, and exposes two `dma_map_ops` variants depending on flush strategy.

## Important APIs/Data Structures
- Initialization: `sbus_iommu_init`, `iommu_init`, `ld_mmu_iommu`.
- Mapping helpers: `__sbus_iommu_map_phys`, `__sbus_iommu_map_sg`, `sbus_iommu_unmap_phys`, `sbus_iommu_unmap_sg`.
- Allocation helpers: `sbus_iommu_alloc`, `sbus_iommu_free`.
- Flush helper: `iommu_flush_iotlb`.
- Backend tables: `sbus_iommu_dma_gflush_ops`, `sbus_iommu_dma_pflush_ops`.

## Control Flow
- Initialization maps IOMMU registers, allocates an aligned page table and bitmap, programs the hardware range/base, and chooses global-flush or per-page-flush DMA ops depending on `flush_page_for_dma_global`.
- Mapping paths validate size and MMIO attributes, optionally flush source pages for DMA, allocate colored DVMA slots from `usemap`, write IOPTEs, invalidate IOTLB entries, and flush the IOMMU page-table memory back to RAM.
- SG mapping iterates the same primitive over all segments.
- Unmap paths clear IOPTEs, invalidate translations, and release bitmap spans.
- Coherent allocation reserves DVMA space, allocates pages, wires both CPU and IOMMU mappings, flushes relevant caches/TLBs, and returns a DVMA-visible buffer.

## Dependencies
- Includes kernel init/MM/slab/DMA/OF/platform headers plus SPARC IO, cacheflush, TLB, bit-map, IOMMU, and DMA headers.
- Depends on platform globals such as `viking_mxcc_present`, `srmmu_modtype`, and `flush_page_for_dma_global`.

## Integration Points
- Registered through `subsys_initcall(iommu_init)` for OF `"iommu"` nodes.
- Selected by `ld_mmu_iommu` during SPARC32 MM setup to establish cacheability and IOPTE flag policy.
- Supplies per-device `dma_map_ops` used by SBUS drivers.

## Risks
- The backend mixes CPU-cache coherency workarounds with DVMA address-color constraints, so hardware-family differences are significant.
- Several error paths panic rather than degrade, reflecting low-level assumptions that may be painful to debug on unusual hardware.

## Test/Build Signals
- Built only for SPARC32 from `mm/Makefile`.
- Good validation requires DMA map/unmap churn, SG mappings, coherent alloc/free paths, and coverage across both global-flush and per-page-flush configurations.
