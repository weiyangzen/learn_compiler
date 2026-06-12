# Research: sources/linux/arch/mips/mm/pgtable-64.c

## Purpose
Implements 64-bit MIPS page-table bootstrap and invalid-table initialization. It prepares PGD, and when not folded, PUD and PMD invalid tables so early kernel mappings have defined fallback entries.

## Important APIs/data structures
- `pgd_init(void *addr)` fills all PGD entries with the correct invalid lower-level table pointer.
- `pmd_init(void *addr)` and `pud_init(void *addr)` populate invalid PMD/PUD tables and are compiled only when those levels are not folded.
- `set_pmd_at(...)` is the transparent hugepage store helper.
- `pagetable_init(void)` initializes `swapper_pg_dir`, invalid tables, and the fixed-map range.

## Control flow
The file first selects which invalid-table pointer a PGD entry should reference based on paging-level folding. `pagetable_init()` then initializes the swapper PGD, optionally seeds the invalid PUD/PMD backing tables, computes the fixmap-aligned virtual base, and uses `fixrange_init()` to instantiate the fixed mapping hierarchy.

## Dependencies
Depends on generic MM infrastructure and MIPS `fixmap`, `pgalloc`, and `tlbflush` support. Exported `pmd_init()` can be consumed by other arch code when PMDs are materialized separately.

## Integration points
Feeds the early kernel address-space setup for 64-bit MIPS and pairs with `pgd_alloc()` in `pgtable.c`. The invalid-table objects are part of the architecture paging contract used by allocation and TLB refill code.

## Risks
The logic is highly configuration-sensitive because folded and non-folded page-table levels change which invalid table pointer is legal. A wrong entry type would break page walks globally rather than for a single mapping.

## Test/build signals
Conditional compilation on `__PAGETABLE_PUD_FOLDED`, `__PAGETABLE_PMD_FOLDED`, and `CONFIG_TRANSPARENT_HUGEPAGE` is the main build signal. `EXPORT_SYMBOL_GPL(pmd_init)` indicates out-of-file use, but the functionality is still boot-path oriented.
