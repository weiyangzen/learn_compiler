# Research: sources/linux/include/linux/scatterlist.h

## Purpose
Defines scatter-gather list storage, chaining, DMA metadata accessors, allocation helpers, and page/mapping iterators for buffers represented as non-contiguous physical pages.

## Important APIs/Data Structures
Key structures are `struct scatterlist`, `struct sg_table`, `struct sg_append_table`, `struct sg_page_iter`, `struct sg_dma_page_iter`, and `struct sg_mapping_iter`. Important APIs/macros include `sg_next()`, `sg_assign_page()`, `sg_set_page()`, `sg_set_folio()`, `sg_page()`, `sg_set_buf()`, `for_each_sg()`, `sg_chain()`, `sg_mark_end()`, `sg_dma_address()`, `sg_dma_len()`, `sg_phys()`, `sg_virt()`, `sg_alloc_table()`, `sg_free_table()`, `sg_alloc_table_from_pages()`, `sg_copy_*()`, `for_each_sg_page()`, and `sg_miter_*()`.

## Control Flow
`page_link` stores the page pointer plus `SG_CHAIN` and `SG_END` in the low bits. Iteration normally increments `sg`, but `sg_next()` detects chain markers and jumps to the next segment array. Table allocation helpers build chained lists when entries exceed single-allocation limits. Page iterators walk each SG entry page by page; mapping iterators map pages, expose `addr`/`length`, and require `sg_miter_stop()` to release mappings or flush writes.

## Dependencies
Includes string/types/bug/mm helpers and `asm/io.h`; relies on page, folio, DMA address, `virt_to_page()`, `page_to_phys()`, `page_address()`, and configuration flags such as `CONFIG_NEED_SG_DMA_LENGTH`, `CONFIG_NEED_SG_DMA_FLAGS`, `CONFIG_SGL_ALLOC`, and `CONFIG_SG_POOL`.

## Integration Points
This is the common buffer contract between block, DMA, crypto, networking, and device drivers. DMA users must iterate only the mapped entry count returned by DMA mapping and read bus addresses through `sg_dma_address()`/`sg_dma_len()`.

## Risks
Directly writing `page_link` or page pointers can corrupt chain/end bits. DMA flags are meaningful only when the DMA API sets them. `sg_virt()` and `sg_phys()` require pages to have suitable mappings or physical addresses. Mapping iterators can leak mappings or lose writes if stopped incorrectly.

## Test/Build Signals
Build signals include all config combinations for DMA length/flags, SGL allocation, and SG chaining. Runtime signals include DMA map/unmap tests, split/copy/zero buffer tests, chained-list traversal, and debug SG checks for invalid page alignment or chain misuse.
