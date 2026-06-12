# Research: sources/linux/arch/powerpc/include/asm/pgalloc.h

## Purpose
Defines the top-level PowerPC page-table allocation facade shared by Book3S and nohash builds, including common GFP policy and PTE-fragment allocation helpers.

## Important APIs/data structures
- `pgtable_gfp_flags()` adds `__GFP_ACCOUNT` for non-`init_mm` allocations.
- `PGALLOC_GFP` defines the zeroed default allocation policy.
- `pte_fragment_alloc()`, `pte_alloc_one_kernel()`, `pte_alloc_one()`, `pte_fragment_free()`, `pte_free_kernel()`, `pte_free()`, and `pte_free_defer()` manage fragment-backed PTE pages.
- `MAX_PGTABLE_INDEX_SIZE`, `pgtable_cache[]`, and `PGT_CACHE()` define kmem-cache lookup policy.

## Control flow
Callers request a PTE page or fragment through the facade, which chooses fragment allocation and accounting behavior, then delegates to `asm/book3s/pgalloc.h` or `asm/nohash/pgalloc.h` for deeper-level operations.

## Dependencies
Includes `linux/mm.h` and either the Book3S or nohash backend headers.

## Integration points
This is the arch-level page-table allocator entry point used by generic mm code and both MMU families on PowerPC.

## Risks
Fragment-backed PTE allocation and low-bit cache-index tagging impose alignment and teardown assumptions that must stay synchronized with backend free logic.

## Test/build signals
Signals include page-table allocation/free coverage for both Book3S and nohash builds, especially deferred PTE free paths.
