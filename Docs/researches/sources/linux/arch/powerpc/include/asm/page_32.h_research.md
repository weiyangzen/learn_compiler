# Research: sources/linux/arch/powerpc/include/asm/page_32.h

## Purpose
Supplies 32-bit PowerPC page-size-dependent constants and the basic page-clearing/copying primitives.

## Important APIs/data structures
- `VMA_DATA_DEFAULT_FLAGS` aliases the 32-bit default executable data-VM policy.
- `PTE_SHIFT` varies with 256K pages and 8xx 16K-page fragmenting.
- `pte_basic_t` is either `unsigned long long` or `unsigned long` depending on `CONFIG_PTE_64BIT`.
- `clear_page()` uses `dcbz`, and `copy_page()` is declared externally.
- `PGD_T_LOG2` and `PTE_T_LOG2` expose compile-time object-size logs.

## Control flow
Build-time branches choose the logical number of PTEs per page. Runtime page clearing loops over cache lines and issues `dcbz` after alignment checking.

## Dependencies
Uses cache parameters, `asm/bug.h`, and generic getorder helpers.

## Integration points
Included by `asm/page.h`; its type and shift definitions flow into 32-bit pgtable code and low-level memory primitives.

## Risks
`clear_page()` assumes cacheable memory and proper alignment. The `PTE_SHIFT` branches also directly affect 32-bit page-table geometry.

## Test/build signals
Signals include 32-bit builds with and without `CONFIG_PTE_64BIT`, plus runtime use of `clear_page()` and `copy_page()` in normal memory management paths.
