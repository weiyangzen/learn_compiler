# Research: sources/linux/include/linux/pgalloc.h

## Purpose
Provides generic wrappers for kernel page-table population at PGD and P4D levels, while including architecture page-table allocation primitives.

## Important APIs/Data Structures
The header includes `linux/pgtable.h` and `asm/pgalloc.h`. It defines `pgd_populate_kernel(addr, pgd, p4d)` and `p4d_populate_kernel(addr, p4d, pud)` macros. These call the normal populate function against `init_mm` and conditionally invoke `arch_sync_kernel_mappings()` based on `ARCH_PAGE_TABLE_SYNC_MASK`.

## Control Flow
Kernel mapping code populates a top-level entry, then the macro checks whether the architecture requires synchronization for that modified level. The macros are used instead of functions so compiler optimization can remove unreachable page-table-level calls in configurations where those levels fold away.

## Dependencies
Depends on `init_mm`, `pgd_populate()`, `p4d_populate()`, `ARCH_PAGE_TABLE_SYNC_MASK`, `PGTBL_PGD_MODIFIED`, `PGTBL_P4D_MODIFIED`, and `arch_sync_kernel_mappings()`.

## Integration Points
Used by kernel page-table builders such as KASAN or architecture MM setup when creating kernel mappings.

## Risks
The macro form means arguments must be safe for single evaluation in the visible body. Incorrect sync-mask definitions can leave stale architecture mappings. Callers must pass the correct address range for synchronization.

## Test/Build Signals
Multi-level page-table configuration builds are the key signal, especially folded-level variants. Runtime boot tests with KASAN or other early mapping users should validate no missing symbol or stale mapping issues.
