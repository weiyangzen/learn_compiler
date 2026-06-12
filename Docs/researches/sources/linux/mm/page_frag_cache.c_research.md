# Research: sources/linux/mm/page_frag_cache.c

## Purpose

`page_frag_cache.c` implements a small page-fragment allocator. It lets callers carve arbitrary-size fragments from an order-0 or higher-order page while tracking fragment lifetime through the backing page's reference count. The file is designed for networking users such as skb heads and skb fragment storage, where many small allocations can efficiently share a page.

## Important APIs/Data Structures

The central data structure is `struct page_frag_cache`, which stores an encoded backing page pointer, the next fragment offset, and a `pagecnt_bias` used to batch page reference accounting.

Public APIs are `__page_frag_alloc_align()`, `page_frag_cache_drain()`, `__page_frag_cache_drain()`, and `page_frag_free()`.

Internal helpers encode and decode page-cache state: `encoded_page_create()`, `encoded_page_decode_order()`, `encoded_page_decode_virt()`, and `encoded_page_decode_page()`. The encoded word stores the virtual page address plus low-bit metadata for allocation order and pfmemalloc state.

## Control Flow

Allocation starts in `__page_frag_alloc_align()`. If the cache has no page, it calls `__page_frag_cache_refill()` to allocate a backing page, preferring `PAGE_FRAG_CACHE_MAX_ORDER` when page size is smaller than the maximum cache size and falling back to order 0. The refill records the order and `page_is_pfmemalloc()` state in `nc->encoded_page`.

After refill, allocation adds a large reference bias to the page, sets `pagecnt_bias` to `PAGE_FRAG_CACHE_MAX_SIZE + 1`, and resets `offset` to zero. Each fragment allocation aligns `nc->offset`, checks that `offset + fragsz` fits in the backing page size, decrements `pagecnt_bias`, advances `offset`, and returns the encoded virtual base plus the fragment offset.

When the current backing page lacks space, requests larger than a page fail rather than dropping the cache page in low-memory fallback cases. Otherwise the allocator subtracts the remaining bias from the page. If other fragment references still exist, it refills with a new page. If the old page's count reaches zero and it is not pfmemalloc, the code reuses the same page by resetting its count and offset. Pfmemalloc pages are released instead of reused.

`page_frag_cache_drain()` releases the cache's outstanding bias through `__page_frag_cache_drain()` and clears `encoded_page`. `__page_frag_cache_drain()` subtracts a supplied count and frees the page if that reaches zero. `page_frag_free()` frees an individual fragment by finding the head page from the address and freeing the page when the last fragment reference drops.

## Dependencies

This file depends on page allocation APIs, GFP flags, page reference helpers, compound page order, `virt_to_page()`, `virt_to_head_page()`, and `free_frozen_pages()` from the core MM. It includes `linux/page_frag_cache.h` for cache constants, bit masks, and the `encoded_page_decode_pfmemalloc()` helper used by the allocation path.

The implementation assumes page addresses are aligned such that low bits can encode order and pfmemalloc metadata. `BUILD_BUG_ON()` checks ensure the maximum order and pfmemalloc bit fit in the encoded representation.

## Integration Points

The page fragment cache sits between high-frequency networking allocations and the core page allocator. Refill calls `__alloc_pages()` on the current NUMA memory node. Drain and final fragment free return backing pages with `free_frozen_pages()`.

The exported symbols allow network stack and drivers to allocate aligned fragments, drain per-CPU or per-socket fragment caches, and free fragments once skb users drop them.

Pfmemalloc state is preserved in the encoded page. The allocator avoids recycling pfmemalloc pages after the cached page is exhausted, which prevents emergency-reserve pages from being kept in ordinary fragment caches longer than necessary.

## Risks

The encoded pointer format is sensitive to page alignment and mask definitions. If order or pfmemalloc bits overlap with address bits, decode helpers would return invalid pages or virtual addresses.

Reference biasing is efficient but subtle. A wrong `pagecnt_bias`, missing drain, or incorrect subtract count can leak pages or prematurely free pages still referenced by fragments.

The allocator reuses a page when the biased count reaches zero. That depends on no external fragment users remaining; misuse by callers that fail to hold or drop references correctly can corrupt active data.

Large fragment requests can fail after fallback to an order-0 page. Callers must handle NULL returns even when smaller fragments would succeed.

Pfmemalloc handling matters for memory pressure. Reusing pfmemalloc pages for normal traffic would hold emergency memory in caches, while freeing them too eagerly could increase allocation churn.

## Test/Build Signals

Build signals include the compile-time `BUILD_BUG_ON()` checks around encoded page metadata. Runtime debug signals include the `VM_BUG_ON_PAGE()` in `__page_frag_cache_drain()` if a page with zero refcount is drained.

Functional tests should cover aligned and unaligned fragment sizes, exhaustion and refill, order-0 fallback, requests larger than `PAGE_SIZE`, cache drain with outstanding bias, individual `page_frag_free()` calls, compound backing pages, and pfmemalloc-backed pages. Stress tests should focus on reference balance under many small fragments and repeated drain/refill cycles.
