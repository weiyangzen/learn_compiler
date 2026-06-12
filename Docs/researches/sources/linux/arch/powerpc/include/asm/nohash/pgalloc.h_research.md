# Research: sources/linux/arch/powerpc/include/asm/nohash/pgalloc.h

## Purpose
Provides shared nohash page-table allocation and deferred-free helpers, then dispatches to the 32-bit or 64-bit specialized allocators.

## Important APIs/data structures
- Declares `tlb_remove_table()` and, on PPC64, `tlb_flush_pgtable()`.
- `pgd_alloc()` allocates a top-level table and clones kernel entries from `swapper_pg_dir` on 8xx.
- `pgd_free()`, `pgtable_free()`, `pgtable_free_tlb()`, `__tlb_remove_table()`, and `__pte_free_tlb()` implement immediate or deferred destruction.
- Includes the platform-specific `asm/nohash/64/pgalloc.h` or `asm/nohash/32/pgalloc.h`.

## Control flow
Allocation goes through `PGT_CACHE()` and `pgtable_gfp_flags()`. Freeing either releases PTE fragments directly or encodes the cache-index shift into the pointer low bits so TLB gather teardown can recover the correct free operation later.

## Dependencies
Uses `linux/mm.h`, `linux/slab.h`, the generic pgalloc helpers from `asm/pgalloc.h`, and architecture symbols like `swapper_pg_dir` and `MAX_PGTABLE_INDEX_SIZE`.

## Integration points
This is the nohash backend under `asm/pgalloc.h`; it is consumed by fault-time table allocation, exit/teardown code, and TLB gather cleanup.

## Risks
Pointer tagging in `pgtable_free_tlb()` depends on page-table alignment and the `MAX_PGTABLE_INDEX_SIZE` mask. Any mismatch can free the wrong cache object or mis-handle fragment-backed PTE pages.

## Test/build signals
Signals include successful nohash builds, page-table allocation/free stress, and teardown paths that defer table freeing through the TLB gather infrastructure.
