# Research: sources/linux/arch/powerpc/include/asm/nohash/pte-e500.h

## Purpose
Defines the PTE bit layout and size-decoding helpers for Book3E/e500 systems, matching the optional embedded page-table hardware format.

## Important APIs/data structures
- `_PAGE_*` macros encode presence, BAP read/write/exec permissions, page size, dirty/accessed state, U0-U3 attributes, and WIMGE cache controls.
- Higher-level combinations `_PAGE_EXEC`, `_PAGE_READ`, `_PAGE_WRITE`, `PAGE_KERNEL_*`, `_PAGE_RW*`, and `_PAGE_SPECIAL` adapt the hardware format to Linux semantics.
- `pte_mkexec()`, `pte_huge_size()`, `pmd_leaf()`, `pmd_leaf_size()`, `pud_leaf()`, and `pud_leaf_size()` expose execution and huge-leaf decoding.

## Control flow
The header is mostly declarative; runtime code composes PTEs with the bit macros, decodes huge-leaf sizes from `_PAGE_PSIZE_MSK`, and determines whether PMD/PUD entries are leaves before descending the walk.

## Dependencies
Includes `asm/pgtable-masks.h` and relies on page-table types and configuration state such as `CONFIG_PPC32`/`CONFIG_PPC64`.

## Integration points
Included by both 32-bit and 64-bit nohash pgtable code for e500/Book3E systems, especially hugepage, leaf-detection, and permission-manipulation paths.

## Risks
The file defines both hardware-facing permission bits and Linux-level aliases. Mixing supervisor-only and user-visible execute bits incorrectly would create subtle access regressions.

## Test/build signals
Signals include e500/Book3E builds, hugepage size decoding, and PMD/PUD leaf handling in page-table walkers.
