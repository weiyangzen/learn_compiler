# Research: sources/linux/arch/sh/include/asm/pgalloc.h

## Purpose
Implements SH page-table allocation and free helpers used by generic MM page-table management.

## Important APIs/Data Structures
- Primary callable routines include `pgd_alloc`, `pgd_free`, `pud_populate`, `pmd_free`, `pmd_populate_kernel`, `pmd_populate`.
- Important macros and constants include `__ASM_SH_PGALLOC_H`, `__HAVE_ARCH_PMD_ALLOC_ONE`, `__HAVE_ARCH_PMD_FREE`, `__HAVE_ARCH_PGD_FREE`, `__pmd_free_tlb(tlb, pmdp, addr)`, `__pte_free_tlb(tlb, pte, addr)`.
- Direct include dependencies visible in the file are `<linux/mm.h>`, `<asm/page.h>`, `<asm-generic/pgalloc.h>`.

## Control Flow
- The file's executable flow is concentrated in `pgd_alloc`, `pgd_free`, `pud_populate`, `pmd_free`, `pmd_populate_kernel`, `pmd_populate`, which are the main entry points other SH code reaches.
- Runtime flow normally enters through generic MM helpers, which then use these macros and inline helpers while building, tearing down, or validating mappings.

## Dependencies
- Direct include dependencies are `<linux/mm.h>`, `<asm/page.h>`, `<asm-generic/pgalloc.h>`.
- Cross-file linkage is visible through extern declarations like `pgd_alloc`, `pgd_free`, `pud_populate`, `pmd_free`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Core memory-management code integrates these helpers during map, fault, TLB, and teardown operations.

## Risks
- Page-table definition bugs corrupt translation state and tend to fail late in boot, on mmap-heavy workloads, or during fault handling.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `pgd_alloc`, `pgd_free`, `pud_populate`, `pmd_free`, `pmd_populate_kernel`, `pmd_populate`.
- Boot, mmap activity, fork/exec, and page-fault-heavy workloads are the best signals that the mapping definitions remain coherent.
- File shape signal: this header is 38 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
