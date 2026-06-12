# Research: sources/linux/include/linux/page_frag_cache.h

## Purpose
Declares the page fragment cache used to satisfy small network/buffer allocations from reusable page or folio fragments.

## Important APIs/data structures
`struct page_frag_cache` tracks the current encoded virtual address/page, offset, size, page count/bias, and pfmemalloc state. APIs initialize/drain caches and allocate fragments through `page_frag_alloc` and related helpers.

## Control flow
A caller initializes a cache, requests fragments of a given size, receives an aligned pointer carved from the current page/folio, and drains the cache to release the held page reference when no longer needed.

## Dependencies
Depends on page allocation, refcounting, cacheline/page size, GFP flags, and networking allocation conventions.

## Integration points
Integrates network receive/transmit paths and other small-buffer users with efficient page-backed allocation.

## Risks
Fragment lifetime is tied to page references; wrong drain or bias handling can leak pages or reuse memory still owned by consumers. pfmemalloc fragments need special network handling.

## Test/build signals
Build signals are net/core users compiling against the cache structure. Runtime signals include low allocation overhead, balanced page refs on drain, and correct pfmemalloc propagation.
