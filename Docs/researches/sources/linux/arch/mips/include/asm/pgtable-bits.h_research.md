# Research: sources/linux/arch/mips/include/asm/pgtable-bits.h

## Purpose
This header defines the low-level MIPS PTE bit layout. It separates software-managed state from hardware EntryLo bits and adapts the exact bit positions to several CPU and physical-addressing variants.

## Important APIs/Data Structures
The central data structure is the `enum pgtable_bits` family, which assigns `_PAGE_*_SHIFT` positions under different configurations. Derived macros include `_PAGE_PRESENT`, `_PAGE_WRITE`, `_PAGE_ACCESSED`, `_PAGE_MODIFIED`, `_PAGE_HUGE`, `_PAGE_SPECIAL`, `_PAGE_SOFT_DIRTY`, `_PAGE_NO_EXEC`, `_PAGE_NO_READ`, `_PAGE_GLOBAL`, `_PAGE_VALID`, `_PAGE_DIRTY`, `_CACHE_MASK`, `PFN_PTE_SHIFT`, and `_PFN_MASK`. The runtime helper `pte_to_entrylo()` converts a software PTE value into the hardware TLB EntryLo format.

## Control Flow
This header is dominated by compile-time branching. It chooses one bit layout for XPA, another for 36-bit physical addresses on MIPS32, another for R3000 TLBs, and the default layout for R4000-style systems. `pte_to_entrylo()` adds the only real runtime path: when `cpu_has_rixi` is active, it remaps read-inhibit and execute-inhibit bits into the hardware-specific rotated positions expected by newer CPUs.

## Dependencies
The file depends on config symbols such as `CONFIG_XPA`, `CONFIG_CPU_MIPS32`, `CONFIG_CPU_R3K_TLB`, `CONFIG_CPU_HAS_RIXI`, `CONFIG_MIPS_HUGE_TLB_SUPPORT`, `CONFIG_ARCH_HAS_PTE_SPECIAL`, and `CONFIG_HAVE_ARCH_SOFT_DIRTY`. It also relies on basic integer types and on runtime CPU feature variables like `cpu_has_rixi`.

## Integration Points
Higher-level page-table headers use these shifts and masks to build `pgprot_t` values, determine PFN placement, and strip software-only bits before programming TLB entries. `pte_to_entrylo()` is the direct handoff point from Linux PTE state to hardware-visible translation state.

## Risks
This header is bit-encoding critical. Any mistake in a shift or mask corrupts permissions, caching attributes, or PFN extraction. The conditional `cpu_has_rixi` path is especially sensitive because it combines compile-time and runtime feature selection.

## Test/Build Signals
Build coverage across configuration matrices is essential because many branches are mutually exclusive. Runtime confidence comes from correct page protections, coherent cache attribute handling, and stable TLB programming on both legacy and RIXI-capable CPUs.
