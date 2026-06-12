# Research: sources/linux/lib/scatterlist.c

## Purpose
`scatterlist.c` implements the generic Linux scatter-gather list helpers: entry counting, table allocation/freeing, page-backed SGL construction, mapping iterators, linear-buffer copy/zero operations, and `iov_iter` extraction into SG tables. It is the central library layer behind block, DMA, crypto, networking, and filesystem paths that need to describe non-contiguous memory as ordered segments.

## Important APIs/Data Structures
- `struct scatterlist`, `struct sg_table`, and `struct sg_append_table` are the main data structures.
- Counting and lookup APIs include `sg_nents()`, `sg_nents_for_len()`, `sg_nents_for_dma()`, and `sg_last()`.
- Allocation APIs include `__sg_alloc_table()`, `sg_alloc_table()`, `sg_alloc_append_table_from_pages()`, `sg_alloc_table_from_pages_segment()`, and optional `CONFIG_SGL_ALLOC` helpers `sgl_alloc_order()`, `sgl_alloc()`, `sgl_free*()`.
- Iteration and mapping APIs include `__sg_page_iter_start()`, `__sg_page_iter_next()`, `__sg_page_iter_dma_next()`, `sg_miter_start()`, `sg_miter_next()`, `sg_miter_stop()`, and `sg_miter_skip()`.
- Buffer helpers include `sg_copy_buffer()`, `sg_copy_from_buffer()`, `sg_copy_to_buffer()`, `sg_pcopy_from_buffer()`, `sg_pcopy_to_buffer()`, and `sg_zero_buffer()`.
- `extract_iter_to_sg()` dispatches from `iov_iter_type()` to user, bvec, kvec, folioq, and xarray extraction helpers.

## Control Flow
Basic SG operations walk chains with `sg_next()` and `for_each_sg()`. Allocation splits large tables into chunks no larger than `SG_MAX_SINGLE_ALLOC`; when more chunks are needed, the last entry of each chunk becomes a chain pointer and the visible entry count excludes that chain slot. Freeing reverses this by following chain pointers and calling the allocator-specific free callback.

Page-array construction first merges physically contiguous pages, bounded by `max_segment`, then fills SG entries through the append-table state. Mapping iteration starts a page iterator, maps one page-sized segment with `kmap*()`, lets the caller consume bytes, and unmaps/flushed on `sg_miter_stop()`. Copy and zero helpers are thin loops around that iterator.

`extract_iter_to_sg()` is a type switch. User-backed iterators pin pages and unwind pins on failure; bvec, kvec, folioq, and xarray iterators only reference existing pages/folios and advance the iterator by the amount extracted.

## Dependencies
The file depends on `linux/scatterlist.h`, `linux/highmem.h`, `linux/bvec.h`, `linux/uio.h`, `linux/folio_queue.h`, `linux/kmemleak.h`, slab allocation, page allocation, kmap APIs, xarray RCU traversal, and the architecture SG-chain configuration.

## Integration Points
Exported symbols make this file part of the kernel-wide memory/DMA substrate. DMA mapping code consumes `sg_dma_len()` and `sg_dma_address()` values populated elsewhere. `sg_pool.c` reuses `__sg_alloc_table()` and `__sg_free_table()` with a mempool allocator. `sg_split.c` uses `sg_nents()` and copies SG entries produced by this file.

## Risks
Chunked table allocation is sensitive to off-by-one mistakes because one slot may be a chain pointer rather than payload. Append-table merging mutates the previous entry and must restore length on allocation failure. Mapping iteration requires callers to stop the iterator after partial consumption, or pages may stay mapped and dirty data may not be flushed. User iterator extraction must keep pin/unpin symmetry on all errors.

## Test/Build Signals
Build coverage depends on SG-chain options, `CONFIG_SGL_ALLOC`, highmem/kmap variants, and iterator type support. Runtime validation should include chained tables, append calls across contiguous and non-contiguous pages, partial copy/zero with skips, and extraction for each supported `iov_iter` type. `sources/linux/lib/test_bitmap.c` only indirectly touches scatter/gather-like bitmap helpers; this file needs SG-specific kernel tests or subsystem tests.
