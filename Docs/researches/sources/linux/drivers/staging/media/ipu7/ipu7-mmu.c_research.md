# Research: sources/linux/drivers/staging/media/ipu7/ipu7-mmu.c

## Purpose
This file implements the IPU7 MMU page-table and hardware initialization layer. It allocates two-level 4K page tables with dummy mappings, maps and unmaps IOVAs, initializes MMU/ZLX/UAO hardware registers from variant data, creates a trash-buffer IOVA range, invalidates TLBs, and tears down the DMA mapping domain.

## Important APIs/Data Structures
- Page constants define 4K pages, 1024-entry L1/L2 tables, and page-table PFN encoding.
- `tlb_invalidate()` writes invalidate registers for every MMU instance and polls completion.
- `ipu7_mmu_map()` and `ipu7_mmu_unmap()` validate alignment and update L2 page-table entries.
- `ipu7_mmu_iova_to_phys()` resolves an IOVA through the current L2 table.
- `ipu7_mmu_hw_init()` programs AT/ZLX register state and allocates the trash mapping once.
- `ipu7_mmu_hw_cleanup()` marks hardware not ready.
- `ipu7_mmu_init()` builds runtime MMU state from `struct ipu7_hw_variants`; `ipu7_mmu_cleanup()` destroys it.

## Control Flow
Initialization allocates dummy page and dummy L2 table, fills the L1 table with dummy L2 entries, creates the IOVA allocator, copies per-variant MMU hardware descriptors, and records MMIO bases. Hardware init writes the L1 table base, user info, refill/collapse settings, IRQ masks, L1/L2 stream block sizes, UAO plane-to-TLB mapping, and ZLX configuration. Mapping allocates an L2 table on first use for an L1 slot, DMA maps it, updates/flushed the L1 entry, writes page PFNs into L2 entries, flushes cache lines, and rolls back on allocation failure. Cleanup unmaps trash IOVA, unmaps allocated L2 tables and page tables, frees dummy pages/tables, and releases the IOVA domain.

## Dependencies
The file depends on Linux DMA mapping, IOVA allocator, cache flush, page allocation, polling, and spinlocks. It uses IPU7 DMA/device definitions, platform register constants, and hardware variant descriptors supplied through local IPU7 headers.

## Integration Points
`ipu7-isys.c` calls `ipu7_mmu_hw_init()` during probe and runtime resume, and `ipu7_mmu_hw_cleanup()` during runtime suspend/probe completion. IPU7 DMA helpers use the mapping domain and `tlb_invalidate()` callback when mapping buffers for ISYS/PSYS devices. The parent device initialization supplies the MMU hardware variant table consumed by `ipu7_mmu_init()`.

## Risks
Page-table memory is manually DMA-mapped and cache-flushed; missing flushes or wrong PFN shifts would break device translation. `ipu7_mmu_iova_to_phys()` assumes the L2 table exists for the IOVA. `l2_unmap()` logs but continues if asked to unmap dummy entries, so callers must track mappings accurately. The trash buffer maps many IOVA pages to one physical page and must be released exactly once. Hardware-ready state protects TLB invalidation but does not serialize all mapping updates by itself.

## Test/Build Signals
Build validates exported namespace symbols and hardware descriptor field use. Runtime signals include successful MMU hardware init on probe/resume, DMA buffer mapping without IOMMU faults, TLB invalidation completion before timeout, no unaligned map/unmap errors, and clean MMU cleanup without leaked IOVAs or DMA mappings.
