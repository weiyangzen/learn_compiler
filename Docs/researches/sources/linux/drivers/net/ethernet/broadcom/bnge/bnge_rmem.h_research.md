# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_rmem.h

## Purpose
`bnge_rmem.h` defines BNGE ring-memory and firmware backing-store memory structures, page-size policy, context type IDs, backing-store flags, and exported memory allocation APIs. It is the shared memory-layout contract between netdev ring setup, HWRM backing-store configuration, and resource sizing.

## Important APIs/Data Structures
- `struct bnge_ring_mem_info` describes one ring or page-table allocation: page count/size, flags, depth, page arrays, DMA arrays, page table DMA memory, optional vmalloc shadow memory, and optional context initializer.
- `struct bnge_ctx_pg_info` stores context backing-store entries, page arrays, DMA arrays, nested page-table pointers, and the ring memory descriptor for a context instance.
- `struct bnge_ctx_mem_type` stores firmware qcaps for a context type, including type, entry size, flags, instance bitmap, initialization bytes, min/max entries, split entries, and page info.
- `struct bnge_ctx_mem_info` owns the array of context types and global context flags.
- `struct bnge_ring_struct` pairs ring memory with firmware ring ID, group/map index, handle, and queue ID.
- Public APIs allocate/free rings, allocate/free context memory, and initialize ring structures from `struct bnge_net`.

## Control Flow
The header has no runtime flow except the `BNGE_SET_CTX_PAGE_ATTR()` macro, which chooses firmware page-size attributes based on `BNGE_PAGE_SIZE`. Page-size macros constrain the hardware page size to supported 4K/8K/64K values and cap RX page size below 64K for 16-bit RXBD length limits. Implementations in `bnge_rmem.c` use context type IDs and flags to allocate and configure backing-store memory.

## Dependencies
- Uses HSI constants for backing-store qcaps/config request types and page-size attributes.
- Requires Linux DMA address types and page constants through includers.
- Forward-declares `struct bnge_ctx_mem_type`, `struct bnge_dev`, and `struct bnge_net` to keep this header lightweight.

## Integration Points
- `bnge_netdev.h` and `bnge_netdev.c` embed `struct bnge_ring_struct` in RX/TX/NQ/CP rings and rely on page-size/count constants.
- `bnge_hwrm_lib.c` fills context capability fields and reads ring page attributes for `HWRM_FUNC_BACKING_STORE_CFG_V2`.
- `bnge_resc.h` uses `bnge_adjust_pow_two()` alongside page sizing to derive descriptor page counts.
- Device init/teardown outside this subset uses `bnge_alloc_ctx_mem()` and `bnge_free_ctx_mem()` around firmware backing-store lifecycle.

## Risks
- Page-size macros are architecture-dependent; changing them affects descriptor counts, ring masks, backing-store page-table depth, and RX buffer limits.
- `MAX_CTX_PAGES` and `MAX_CTX_TOTAL_PAGES` derive from `BNGE_PAGE_SIZE / 8`; page-table assumptions must stay aligned with firmware PTE width.
- Context type constants must match HSI request type values exactly; wrong IDs configure the wrong firmware backing store.
- `BNGE_CTX_V2_MAX` extends through trace types, while `BNGE_CTX_MAX`/`BNGE_CTX_L2_MAX` are smaller subsets; loops must use the correct bound.
- Ring memory flags control PTE validity, ring last bits, and full-page page tables; incorrect flags produce firmware-visible memory layout bugs.

## Test/Build Signals
- Build should cover all supported `PAGE_SHIFT` configurations that affect `BNGE_PAGE_SHIFT` and descriptor page constants.
- Runtime tests should include ring allocation with one page and multiple pages, aggregate rings, context backing-store allocation, and RoCE-enabled context depths.
- Firmware errors during backing-store config or ring allocation are strong signals that page attributes, PTE flags, or context sizing are wrong.
- Static checks should verify all `bnge_ring_mem_info` with `vmem_size` also set `vmem`, and all page arrays have enough slots for computed page counts.
