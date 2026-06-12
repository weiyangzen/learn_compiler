# Research: sources/linux/arch/powerpc/include/asm/nohash/64/pgalloc.h

## Purpose
Implements 64-bit nohash allocation and population helpers for P4D/PUD/PMD levels and declares bookkeeping for vmemmap backing allocations.

## Important APIs/data structures
- `struct vmemmap_backing` links physical backing pages to vmemmap virtual addresses through `vmemmap_list`.
- `p4d_populate()`, `pud_alloc_one()`, `pud_free()`, `pud_populate()`, `pmd_populate_kernel()`, `pmd_populate()`, `pmd_alloc_one()`, and `pmd_free()` provide allocation/population primitives.
- `__pmd_free_tlb()` and `__pud_free_tlb()` hand page-table pages to deferred TLB teardown.

## Control flow
Upper-level allocators kmem-cache allocate PUD/PMD tables, then populate parent entries with direct pointers. Free paths either release immediately or schedule deferred freeing through the TLB gather path.

## Dependencies
Uses slab, cpumask, and percpu headers, plus `PGT_CACHE()`, `pgtable_gfp_flags()`, `p4d_set()`, `pud_set()`, and `pmd_set()` supplied by broader paging code.

## Integration points
Included by `asm/nohash/pgalloc.h` on PPC64 nohash builds. It feeds page-fault allocation, kernel mapping construction, memory hotplug vmemmap work, and TLB gather teardown.

## Risks
The helpers assume cache index sizes match the active page-table geometry. Misaligned cache selection or wrong parent population would corrupt multi-level walks.

## Test/build signals
Signals include successful PPC64 nohash builds, allocation/free coverage for PUD/PMD paths, and memory-hotplug or vmemmap code touching `vmemmap_list`.
