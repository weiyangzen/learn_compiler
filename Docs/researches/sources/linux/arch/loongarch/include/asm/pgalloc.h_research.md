# Research: sources/linux/arch/loongarch/include/asm/pgalloc.h

## Purpose
Defines the LoongArch-side contract for page-table allocation helpers. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: __HAVE_ARCH_PMD_ALLOC_ONE, __HAVE_ARCH_PUD_ALLOC_ONE, __HAVE_ARCH_PTE_ALLOC_ONE_KERNEL, __pte_free_tlb, __pmd_free_tlb, __pud_free_tlb
- functions/hooks: pmd_populate_kernel, pmd_populate, pud_populate, p4d_populate, set_pmd, set_pud, set_p4d, pagetable_init, kernel_pte_init, pagetable_free

## Control Flow
Allocation helpers obtain page-table descriptors from the generic pagetable allocator, run the architecture constructors or zero/init routines, and hand back typed pointers for PTE/PMD/PUD population.

## Dependencies
- includes: <linux/mm.h>, <linux/sched.h>, <asm-generic/pgalloc.h>
- externally provided symbols: pagetable_init, pgd_alloc, populate_kernel_pte

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
Address-translation mistakes are high impact here. Wrong PFN math, ASID handling, or fixmap boundaries can destabilize boot, corrupt memory, or create hard-to-reproduce TLB bugs.

## Test/Build Signals
Signals come from clean MM builds and from runtime paths that allocate page tables, switch address spaces, map pages, and trigger sanitizer or huge-page code without address faults.
