# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-mmu.c

## Purpose
This file implements the IPU6 device MMU mapping layer. It builds a two-level 4 KiB page-table structure for IPU6 IOVA mappings, programs MMU hardware blocks, performs TLB invalidation, and implements the trash-buffer workaround needed by some MMUv2 cache invalidation behavior.

## Important APIs/Data Structures
Public functions are `ipu6_mmu_init()`, `ipu6_mmu_cleanup()`, `ipu6_mmu_hw_init()`, `ipu6_mmu_hw_cleanup()`, `ipu6_mmu_map()`, `ipu6_mmu_unmap()`, and `ipu6_mmu_iova_to_phys()`. Important internal helpers allocate dummy pages, dummy L2 tables, the L1 table, per-L1 L2 tables, and an 8 MiB IOVA trash range mapped to one physical page.

## Control Flow
Initialization copies hardware variant MMU descriptors, resolves MMIO bases, allocates an `ipu6_dma_mapping`, builds dummy page/table state, initializes the IOVA domain, and leaves hardware not-ready. Runtime hardware init writes the L1 table address and MMU info bits, programs L1/L2 stream block starts, allocates the trash buffer if needed, and marks the MMU ready. Map/unmap validate alignment, update L2 entries under a spinlock, flush CPU cache lines for page tables, and invalidate TLBs through the owning MMU callback when used by DMA helpers.

## Dependencies
The file depends on Linux DMA mapping APIs, IOVA allocator, page allocation, cache flushing, IO memory accessors, platform register offsets, `struct ipu6_hw_variants`, and `struct ipu6_dma_mapping`.

## Integration Points
The PCI root driver creates ISYS and PSYS MMUs with platform-specific variants. ISYS runtime PM calls hardware init/cleanup, and queue buffer mapping goes through IPU6 DMA helpers backed by this MMU state.

## Risks
Page-table allocation uses atomic/DMA32 pages and must keep DMA mappings paired on every failure path. `ipu6_mmu_iova_to_phys()` assumes an L2 table exists for the IOVA. Trash-buffer allocation maps many IOVA pages to one physical page and must be cleaned before the IOVA domain is destroyed.

## Test/Build Signals
Build signals include namespace exports under `INTEL_IPU6`. Runtime signals include successful MMU init for each platform variant, no invalid L1/L2 block configuration errors, aligned map/unmap requests, and stable operation across runtime suspend/resume with `ready` gating TLB invalidation.
