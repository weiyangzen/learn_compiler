# Research: sources/linux/arch/sh/include/asm/pgtable-2level.h

## Purpose
Defines the two-level SH page-table geometry, index sizes, and base PTE/PGD encoding helpers.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_PGTABLE_2LEVEL_H`, `PAGETABLE_LEVELS`, `PTE_MAGNITUDE`, `PTE_SHIFT`, `PTE_BITS`, `PGDIR_SHIFT`, `PTRS_PER_PGD`, `USER_PTRS_PER_PGD`.
- Direct include dependencies visible in the file are `<asm-generic/pgtable-nopmd.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Runtime flow normally enters through generic MM helpers, which then use these macros and inline helpers while building, tearing down, or validating mappings.

## Dependencies
- Direct include dependencies are `<asm-generic/pgtable-nopmd.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Core memory-management code integrates these helpers during map, fault, TLB, and teardown operations.

## Risks
- Page-table definition bugs corrupt translation state and tend to fail late in boot, on mmap-heavy workloads, or during fault handling.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_PGTABLE_2LEVEL_H`, `PAGETABLE_LEVELS`, `PTE_MAGNITUDE`, `PTE_SHIFT`, `PTE_BITS`, `PGDIR_SHIFT`, ... without falling back to generic definitions.
- Boot, mmap activity, fork/exec, and page-fault-heavy workloads are the best signals that the mapping definitions remain coherent.
- File shape signal: this header is 24 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
