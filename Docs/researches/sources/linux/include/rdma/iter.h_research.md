# Research: sources/linux/include/rdma/iter.h

## Purpose
This header defines block iterators for walking DMA-mapped scatterlists and user memory as contiguous hardware-page-sized blocks. It supports RDMA drivers that need page-aligned DMA block addresses rather than raw scatterlist entries.

## Important APIs/Data Structures
`struct ib_block_iter` stores the current scatterlist entry, DMA address, number of blocks, SG entry count, advance amount, and page alignment bit. APIs include `__rdma_block_iter_start`, `__rdma_block_iter_next`, `rdma_block_iter_dma_address`, `rdma_for_each_block`, `__rdma_umem_block_iter_start`, `__rdma_umem_block_iter_next`, and `rdma_umem_for_each_dma_block`.

## Control Flow
Callers initialize an iterator with a scatterlist or `ib_umem`, then use the provided `for` macros. Each loop iteration exposes the aligned DMA address for the current block and advances through SG entries until all page-sized blocks are consumed.

## Dependencies
It depends on Linux scatterlist DMA metadata and `rdma/ib_umem.h` helpers such as umem SG table and DMA block counts. Correct behavior assumes the input SG list has already been DMA-mapped.

## Integration Points
Memory registration and page-list programming paths in RDMA providers can use this iterator to populate hardware page tables. The umem wrapper is the integration point with user memory pinning and DMA mapping.

## Risks
Incorrect page size, unmapped SG entries, or stale DMA metadata can yield invalid hardware page tables. Iterator state is internal and must not be mutated by callers. Alignment-sensitive drivers can fail subtly if the SG layout is not compatible with the requested `pgsz`.

## Test/Build Signals
Build signals include users that compile against the iterator macros with both raw SG and `ib_umem` inputs. Runtime signals are MR registration tests over fragmented SG lists, non-zero SG offsets, different page sizes, and boundary cases where blocks cross scatterlist entries.
