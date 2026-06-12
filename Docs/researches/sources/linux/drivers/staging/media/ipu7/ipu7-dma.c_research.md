# Research: sources/linux/drivers/staging/media/ipu7/ipu7-dma.c

## Purpose
Implements IPU7 DMA allocation, IOVA mapping, scatterlist mapping, cache synchronization, mmap support, and cleanup over the driver MMU aperture.

## Important APIs/Data Structures
`struct vm_info` tracks allocated pages, IPU IOVA, kernel vmap address, and size on `mmu->vma_list`. Public exports include sync helpers, `ipu7_dma_alloc/free`, `ipu7_dma_mmap`, scatterlist map/unmap, and sgtable wrappers.

## Control Flow
Allocation reserves an IOVA range, allocates zeroed pages, maps each page for PCI DMA, maps PCI DMA addresses into the IPU MMU at the IOVA, vmaps pages for CPU access, records metadata, and returns the CPU pointer plus IPU DMA handle. Free reverses vmap, PCI unmap, IPU MMU unmap, page free, TLB invalidate, IOVA free, and metadata free. Scatterlist map verifies zero offsets, counts pages, allocates or reserves an IOVA region, maps each sg DMA address into IPU MMU, and rewrites `sg_dma_address()` to the IPU IOVA; unmap restores PCI DMA addresses from the MMU translation, unmaps the IPU range, invalidates TLB, and frees the IOVA.

## Dependencies
Uses cache flushing, DMA mapping, IOVA, vmalloc, scatterlist, local IPU7 bus/MMU headers, and firmware-code region constants for reserved mappings.

## Integration Points
`ipu7-boot.c` allocates boot config and syscom queue memory through this layer. `ipu7-fw-isys.c` allocates subsystem config. Firmware code mapping can use `DMA_ATTR_RESERVE_REGION`.

## Risks
`ipu7_dma_map_sg()` returns `0` on allocation/map failures, which sgtable wrapper treats as success after setting `nents` to zero. DMA sync assumes all allocations are in `vma_list`. Scatterlist entries with nonzero offset are rejected. Error unwinding depends on the loop index matching mapped pages exactly.

## Test/Build Signals
Runtime signals include successful firmware boot allocations, no WARNs from sync/free lookup, valid mmap insertion, and TLB invalidation after unmap. Fault injection around DMA map failures would exercise the highest-risk paths.
