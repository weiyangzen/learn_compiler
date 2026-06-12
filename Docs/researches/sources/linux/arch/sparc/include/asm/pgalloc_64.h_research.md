# Research: sources/linux/arch/sparc/include/asm/pgalloc_64.h

## Purpose
SPARC64 page-table allocator helpers built around slab-backed page-table caches and inlined population helpers.

## Important APIs/Data Structures
- Key macros/constants: `p4d_populate`, `pud_populate`, `pte_free_defer`, `pmd_populate_kernel`, `pmd_populate`, `__pmd_free_tlb`, `__pud_free_tlb`.
- Exported or inline entry points: `p4d_set`, `kmem_cache_alloc`, `kmem_cache_free`, `pud_set`, `pte_alloc_one_kernel`, `pte_alloc_one`, `pte_free_kernel`, `pte_free`, and 4 more.
- Important data structures/types: `kmem_cache`, `mm_struct`, `mmu_gather`.

## Control Flow
The expected flow is allocation, population, and deferred teardown of page-table levels. Callers obtain pgd/pmd/pte storage through the exported helpers or inline allocators, fill parent entries with the populate macros, and eventually hand memory back through the matching free hooks or TLB-aware free wrappers.

## Dependencies
- Direct includes: `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/mm.h>`, `<linux/slab.h>`, `<asm/spitfire.h>`, `<asm/cpudata.h>`, `<asm/cacheflush.h>`, `<asm/page.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It integrates with slab allocation, the MM page-table walker, and SPARC64 TLB/TSB maintenance code that expects page-table objects from `pgtable_cache`.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
