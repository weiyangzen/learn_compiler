# Research: sources/linux/arch/arc/include/asm/pgalloc.h

## Purpose
Defines ARC page-table allocation, population, and teardown helpers with awareness of ARC page-table geometry.

## Important APIs/Data Structures
- Inline or declared helpers such as `pmd_populate`, `p4d_populate`, and `pud_populate`: entry points consumed by ARC low-level code.
- Macros/constants such as `__pud_free_tlb`, `__pmd_free_tlb`, and `__pte_free_tlb`: compile-time contract exported by this header.
- Included headers `linux/mm.h`, `linux/log2.h`, and `asm-generic/pgalloc.h`: upstream contracts this header extends or wraps.

## Control Flow
Inline helpers compute how many top-level entries are relevant for user and vmalloc spaces, allocate/free page-table memory with accounting, and wire child tables into parent levels through helpers like `pmd_populate()`, `p4d_populate()`, and `pud_populate()`. The control flow is small but performance-sensitive because these helpers are in the hot path of MM setup.

## Dependencies
- Header dependencies: `linux/mm.h`, `linux/log2.h`, and `asm-generic/pgalloc.h`.
- Configuration coupling: `CONFIG_PGTABLE_LEVELS`.

## Integration Points
Used by ARC MM initialization and the generic page-table management code to instantiate architecture-correct page-table trees.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_PGTABLE_LEVELS`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
