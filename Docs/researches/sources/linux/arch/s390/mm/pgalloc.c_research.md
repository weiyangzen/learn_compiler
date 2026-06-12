# Research: sources/linux/arch/s390/mm/pgalloc.c

## Purpose
Implements s390 page-table and control-region table allocation, ASCE growth for user address spaces, deferred PTE freeing, and construction of simplified non-EDAT ASCEs for special I/O use cases.

## Important APIs/Data Structures
- Table allocators/frees: `crst_table_alloc_noprof()`, `crst_table_free()`, `page_table_alloc_noprof()`, `page_table_free()`, `pte_free_defer()`.
- `crst_table_upgrade()`: expands an `mm_struct` from fewer to more region-table levels as mappings grow.
- Base-ASCE infrastructure: `base_asce_alloc()`, `base_asce_free()`, plus recursive walkers `base_page_walk()`, `base_segment_walk()`, `base_region3_walk()`, `base_region2_walk()`, `base_region1_walk()`.
- `base_pgt_cache`: dedicated slab cache for simple page tables used by the base-ASCE builder.

## Control Flow
Normal MM paths allocate CRST and page tables through the pagetable allocator, initialize them with invalid entries, and tag them as DAT-capable pages. If a process grows beyond its current ASCE coverage, `crst_table_upgrade()` allocates the next outer level, repoints `mm->pgd`, updates `mm->context.asce` and `asce_limit`, then forces all CPUs to reload/flush the active ASCE via `on_each_cpu(__crst_table_upgrade, ...)`. Separately, `base_asce_alloc()` builds a stripped-down region/segment/page-table hierarchy without EDAT large mappings for consumers that need a stable I/O ASCE rather than a CPU-attached address space.

## Dependencies
- Generic pagetable allocator/destructor infrastructure and s390 MM context state.
- Cross-CPU control-register reload and local TLB flush helpers.
- `lra` instruction via `base_lra()` to translate existing kernel virtual addresses into real addresses for the base ASCE.

## Integration Points
- Fundamental allocator backend for s390 page-table creation across normal, THP, and HugeTLB paths.
- `base_asce_alloc()` is explicitly intended for I/O/service-call style consumers that pass ASCEs to hardware/firmware.
- Deferred PTE free integrates with RCU for transparent hugepage teardown.

## Risks
- ASCE upgrade changes live process address-space roots; ordering around `page_table_lock`, control-register reload, and TLB flush is critical.
- The base-ASCE path must never be attached to a CPU, as documented, because it bypasses normal TLB lifecycle rules.
- Recursive free/walk code assumes table-type encodings remain stable across region levels.

## Test/Build Signals
- `CONFIG_TRANSPARENT_HUGEPAGE` adds RCU-based deferred free behavior.
- The use of constructors such as `pagetable_p4d_ctor()` and `pagetable_pgd_ctor()` is a build/runtime signal that page-table metadata is expected by generic MM code.
- Failures surface as allocation errors or address-space growth bugs rather than explicit selftests in this file.
