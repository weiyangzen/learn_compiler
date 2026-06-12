# Research: sources/linux/arch/openrisc/include/asm/pgalloc.h

## Purpose
This header provides page-table allocation and population helpers for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `set_pmd`.
- Important macros and constants include `__ASM_OPENRISC_PGALLOC_H`, `__HAVE_ARCH_PTE_ALLOC_ONE_KERNEL`, `pmd_populate_kernel`, `__pte_free_tlb`.
- The file is built around dependencies from `<asm/page.h>`, `<linux/threads.h>`, `<linux/mm.h>`, `<linux/memblock.h>`, `<asm-generic/pgalloc.h>`.

## Control Flow
- The source is organized around `set_pmd`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<asm/page.h>`, `<linux/threads.h>`, `<linux/mm.h>`, `<linux/memblock.h>`, `<asm-generic/pgalloc.h>`.
- Cross-file linkage is visible through declarations such as `mem_init_done`, `pgd_alloc`, `pte_alloc_one_kernel`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- Its definitions shape OpenRISC memory-management code and must align with the rest of the page, MMU, and fixmap headers in this same include subtree.

## Risks
- This file influences page tables, TLB state, fault handling, or user-memory access, so mistakes can cause hard-to-debug crashes, silent corruption, or security boundary failures.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `set_pmd` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
