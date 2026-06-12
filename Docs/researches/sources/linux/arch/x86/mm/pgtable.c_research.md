# Research: sources/linux/arch/x86/mm/pgtable.c

## Purpose
This file implements x86 page-table allocation, top-level PGD construction/destruction, fixmap helpers, huge-vmap helpers, and several architecture-specific leaf update operations used by generic MM.

## Important APIs/data structures
- Allocation/free: `pte_alloc_one()`, `pgd_alloc()`, `pgd_free()`, `___pte_free_tlb()`, `___pmd_free_tlb()`, `___pud_free_tlb()`, `___p4d_free_tlb()`.
- PGD bookkeeping: `pgd_ctor()`, `pgd_dtor()`, `pgd_page_get_mm()`, `pgd_list_add()/del()`.
- Fixmap/reservation: `reserve_top_address()`, `__native_set_fixmap()`, `native_set_fixmap()`.
- Huge mapping helpers: `p4d_set_huge()`, `pud_set_huge()`, `pmd_set_huge()`, and matching clear/free helpers.
- Access-bit and write-enable helpers: `ptep_set_access_flags()`, `pmdp_set_access_flags()`, `pudp_set_access_flags()`, `ptep_test_and_clear_young()` and variants.

## Control flow
- `pgd_alloc()` allocates a top-level page table, optionally preallocates PMDs for PAE/PTI, calls paravirt hooks, then atomically installs kernel and PTI user-side prepopulation under `pgd_lock`.
- `pgd_free()` tears down leftover preallocated PMDs, removes the PGD from synchronization lists, and frees paravirt state.
- Fixmap helpers write a kernel PTE for a fixed-address slot via `set_pte_vaddr()` and maintain a simple `fixmaps_set` counter.
- Huge-vmap helpers validate MTRR uniformity and mapping shape before installing large kernel mappings.
- The access/young helper functions implement the x86-specific “hardware updates accessed/dirty bits” model for generic MM callers.

## Dependencies
- Depends on page-table allocators/paravirt hooks, `pgd_list`, `pgd_lock`, and TLB helpers from the wider x86 MM layer.
- Uses MTRR queries to decide whether large kernel mappings are legal.
- PTI-related prepopulation relies on `kernel_to_user_pgdp()` semantics from the PTI support code.

## Integration points
- `pgtable_32.c` supplies 32-bit-specific helpers that complement this common file.
- `set_memory.c` relies on fixmap and paging primitives defined here or declared through the same headers.
- PTI and TLB code depend on correct PGD construction, especially for PAE/PTI preallocated PMDs.

## Risks
- PGD/PMD preallocation rules differ sharply between PAE, non-PAE, PTI, and 32/64-bit builds.
- Kernel mapping synchronization through `pgd_list` is easy to break if constructor/destructor ordering changes.
- Huge-vmap correctness depends on MTRR uniformity and leaf-vs-nonleaf detection.

## Test/build signals
- No local selftests live here.
- Build coverage is broad because core MM, vmalloc, fixmap, and PTI all consume this file.
- Runtime issues tend to surface as page-table allocation failures, broken fixmaps, or huge-mapping warnings.
