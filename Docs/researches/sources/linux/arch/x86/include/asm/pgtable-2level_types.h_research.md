# Research: sources/linux/arch/x86/include/asm/pgtable-2level_types.h

## Purpose
Defines the concrete types and geometry for classic 32-bit two-level page tables.

## Important APIs/Data Structures
- `pteval_t`, `pmdval_t`, `pudval_t`, `p4dval_t`, `pgdval_t`, and `pgprotval_t` all collapse to `unsigned long` in this mode.
- `pte_t` stores both `pte` and `pte_low` aliases, matching the native 32-bit hardware format.
- `PGDIR_SHIFT`, `PTRS_PER_PGD`, `PTRS_PER_PMD`, and `PTRS_PER_PTE` define the actual tree shape, including the fact that the PMD layer is folded to one entry.
- `ARCH_PAGE_TABLE_SYNC_MASK` and `PGD_KERNEL_START` provide synchronization and kernel-boundary metadata to generic code.

## Control Flow
Purely declarative. It tells the rest of x86 MM that classic i386 has a folded middle level and 1024-entry top and leaf tables.

## Dependencies
- Includes: `<linux/types.h>`.
- Configuration gates visible in this header: `CONFIG_PAGE_OFFSET`.
- Named types declared locally include `pteval_t`, `pmdval_t`, `pudval_t`, `p4dval_t`, `pgdval_t`, `pgprotval_t`.

## Integration Points
- Included by `pgtable_32_types.h`, which chooses between this file and the PAE type layout.

## Risks
- Type or geometry changes here have immediate ABI consequences for every page-table helper compiled in non-PAE mode.

## Test/Build Signals
- Compile-time 32-bit non-PAE coverage is the key signal.
