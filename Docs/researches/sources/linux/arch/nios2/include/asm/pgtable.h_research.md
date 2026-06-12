# Research: sources/linux/arch/nios2/include/asm/pgtable.h

## Purpose
This header provides page-table accessors, permission helpers, and virtual-memory layout rules for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `set_pmd`, `pgprot_noncached`, `pte_none`, `pte_wrprotect`, `pte_mkclean`, `pte_mkold`.
- Important macros and constants include `_ASM_NIOS2_PGTABLE_H`, `VMALLOC_START`, `VMALLOC_END`, `MODULES_VADDR`, `MODULES_END`, `MKP`.
- The file is built around dependencies from `<linux/io.h>`, `<linux/bug.h>`, `<asm/page.h>`, `<asm/cacheflush.h>`, `<asm/tlbflush.h>`, `<asm/pgtable-bits.h>`.

## Control Flow
- The source is organized around `set_pmd`, `pgprot_noncached`, `pte_none`, `pte_wrprotect`, `pte_mkclean`, `pte_mkold`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/io.h>`, `<linux/bug.h>`, `<asm/page.h>`, `<asm/cacheflush.h>`, `<asm/tlbflush.h>`, `<asm/pgtable-bits.h>`, `<asm-generic/pgtable-nopmd.h>`.
- Cross-file linkage is visible through declarations such as `sizeof`, `paging_init`, `mmu_init`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_NIOS2_KERNEL_MMU_REGION_BASE`, `CONFIG_NIOS2_KERNEL_REGION_BASE`.

## Integration Points
- It is consumed by the Nios II MM implementation in `sources/linux/arch/nios2/mm/`, especially fault, TLB, pgtable, and context-management code.

## Risks
- This file influences page tables, TLB state, fault handling, or user-memory access, so mistakes can cause hard-to-debug crashes, silent corruption, or security boundary failures.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_NIOS2_KERNEL_MMU_REGION_BASE`, `CONFIG_NIOS2_KERNEL_REGION_BASE`.
- Link-time visibility of routines like `set_pmd`, `pgprot_noncached`, `pte_none`, `pte_wrprotect`, `pte_mkclean`, `pte_mkold` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
