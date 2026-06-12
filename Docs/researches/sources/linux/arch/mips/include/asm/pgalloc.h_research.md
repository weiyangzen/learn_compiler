# Research: sources/linux/arch/mips/include/asm/pgalloc.h

## Purpose
This header provides MIPS page-table allocation and population helpers that plug into Linux MM. It supplies the architecture-specific pieces needed to allocate PGD, PUD, and PMD tables and to wire those tables into higher levels of the page-table tree.

## Important APIs/Data Structures
Key entry points are `pmd_populate_kernel`, `pmd_populate`, `pud_populate`, `pmd_alloc_one`, `pud_alloc_one`, `p4d_populate`, `pgd_alloc`, `pgd_init`, and `pmd_init`. The code also defines `__pte_free_tlb`, `__pmd_free_tlb`, and `__pud_free_tlb` in terms of `tlb_remove_ptdesc`.

## Control Flow
Allocation flow is straightforward. Callers request a lower-level page-table page, `pagetable_alloc` returns a `ptdesc`, the corresponding constructor such as `pagetable_pmd_ctor` or `pagetable_pud_ctor` initializes metadata, the raw table address is recovered with `ptdesc_address`, and the architecture initializer like `pmd_init` or `pud_init` fills entries with invalid defaults. Population helpers then encode the child table pointer into the parent entry with `set_pmd`, `set_pud`, or `set_p4d`.

## Dependencies
The header depends on generic MM infrastructure from `linux/highmem.h`, `linux/mm.h`, `linux/sched.h`, and `asm-generic/pgalloc.h`. It also relies on MIPS page-table entry constructors such as `__pmd` and `__pud`, plus `page_address`, `virt_to_ptdesc`, and `pagetable_*` helpers provided elsewhere.

## Integration Points
This file is the bridge between generic page-table creation paths and MIPS-specific table layout rules, especially around folded page-table levels. Compile-time guards around `__PAGETABLE_PMD_FOLDED` and `__PAGETABLE_PUD_FOLDED` determine which levels physically exist.

## Risks
The main risks are mis-synchronizing constructors, initializers, and folding configuration. If a table is allocated without the matching constructor or initialized with the wrong invalid-pointer pattern, later walks may treat garbage as valid page tables.

## Test/Build Signals
Build signals include the `__HAVE_ARCH_PMD_ALLOC_ONE` and `__HAVE_ARCH_PUD_ALLOC_ONE` feature macros, which tell generic MM to use these hooks. Runtime confidence comes from successful process creation, mapping population, and TLB teardown paths that exercise table allocation and freeing.
