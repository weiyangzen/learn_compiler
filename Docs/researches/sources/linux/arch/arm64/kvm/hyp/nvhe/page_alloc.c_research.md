# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/page_alloc.c

## Purpose
This file implements the nVHE buddy allocator and page metadata handling used for hyp stage-1 tables, host stage-2 tables, guest stage-2 tables, and other EL2-private allocations.

## Important APIs/data structures
- `__hyp_vmemmap` is the base of the hyp page metadata array and lets the allocator map between physical pages and `struct hyp_page`.
- Core helpers are `hyp_pool_init()`, `hyp_alloc_pages()`, `hyp_put_page()`, `hyp_get_page()`, and `hyp_split_page()`.
- Internal routines `__find_buddy_nocheck()`, `__find_buddy_avail()`, `__hyp_attach_page()`, and `__hyp_extract_page()` implement buddy merge/split behavior.
- Free-list linkage is stored inside free pages themselves through `struct list_head` nodes mapped by `hyp_page_to_virt()`.

## Control flow
- Pool initialization marks all pages refcounted, then frees the non-reserved suffix into buddy free lists.
- Allocation scans the smallest free area that can satisfy the order, removes one block, and repeatedly splits it until the requested order is reached.
- Freeing decrements the refcount and, when it reaches zero, coalesces with available buddies up to the maximum order before reinserting into the appropriate free list.
- `hyp_split_page()` is a post-processing helper for exact-size users that need each constituent page to have independent metadata after a higher-order allocation.

## Dependencies
- Uses hyp spinlocks, `struct hyp_page` helpers, and generic list primitives.
- Debugging quality depends on `list_debug.c` when list validation is enabled.
- The allocator assumes the hyp vmemmap has already been backed and mapped by initialization code in `mm.c` and `setup.c`.

## Integration points
- `mm.c` uses pools from this file for hyp page tables, fixmaps, stacks, and memcache refills.
- `mem_protect.c` creates both host and guest stage-2 allocators by installing custom MM ops on top of `hyp_alloc_pages()` and `hyp_put_page()`.
- `pkvm.c` and teardown code rely on page refcounts to know when VM metadata is still in use.

## Risks
- Because free-list nodes live inside the pages being managed, zeroing and list unlinking must stay in sync or allocator metadata will self-corrupt.
- The allocator treats pages outside a pool range as “external” and skips coalescing; misuse of that path can strand memory.
- Refcount and buddy-tree mutations must happen under the pool lock or transient zero-refcount states become observable.

## Test/build signals
- The file zeroes pages on free/attach and documents the expectation that allocations return zeroed memory.
- `WARN`-style corruption detection comes indirectly from list debugging if enabled.
- `pool->max_order` is capped by `MAX_PAGE_ORDER`, which is an explicit build/runtime limit on block size.
