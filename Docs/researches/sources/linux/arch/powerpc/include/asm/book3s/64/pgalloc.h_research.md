# Research: sources/linux/arch/powerpc/include/asm/book3s/64/pgalloc.h

## Purpose
Implements PPC64 Book3S page-table allocation/free helpers for both radix and hash modes, including fragment allocation and deferred TLB teardown.

## Important APIs/Data Structures
Important APIs are `radix__pgd_alloc/free()`, `pgd_alloc/free()`, `p4d_populate()`, `pud_alloc_one()`, `__pud_free()`, `pud_populate()`, `pmd_alloc_one()`, `pmd_free()`, `pmd_populate*()`, `__pte_free_tlb()`, `pgtable_free_tlb()`, `__tlb_remove_table()`, and `update_page_count()`. `struct vmemmap_backing` and `direct_pages_count[]` are notable data structures.

## Control Flow
`pgd_alloc()` dispatches by translation mode: radix allocates whole pages or higher-order pages directly, while hash mode uses slab caches and may zero the full table for 64K hugetlb compatibility. Lower-level tables are allocated from caches or fragments, and deferred frees encode the table level for later `mmu_gather` teardown.

## Dependencies
Depends on slab, cpumask, kmemleak, percpu, fragment allocators, and the page-table geometry defined elsewhere. Behavior changes with radix/hash mode and with page-size/hugetlb configuration.

## Integration Points
Integrated directly with generic MM page-table allocation and teardown, as well as with vmemmap accounting and PPC64 fragment management.

## Risks
The mode split and mixed fragment/cache ownership make memory-lifecycle bugs possible. Kmemleak annotations and reserved-page freeing logic also matter because early-boot and slab-backed tables follow different lifetimes.

## Test/Build Signals
Build signals are successful MM compilation across radix/hash and 4K/64K configs. Runtime signals include correct process page-table allocation, no leaks or double frees during teardown, and sane procfs direct-page counts when enabled.
