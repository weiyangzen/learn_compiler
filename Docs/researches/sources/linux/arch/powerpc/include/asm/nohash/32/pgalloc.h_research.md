# Research: sources/linux/arch/powerpc/include/asm/nohash/32/pgalloc.h

## Purpose
Provides the 32-bit nohash PMD population helpers and explicitly documents that real PMD allocation/freeing is mostly a no-op in this layout.

## Important APIs/data structures
- `pmd_free()` and `__pmd_free_tlb()` are empty because the 32-bit nohash layout has no independently allocated PMD level.
- `pmd_populate_kernel()` and `pmd_populate()` store either kernel virtual or physical addresses depending on `CONFIG_BOOKE`, while also setting `_PMD_PRESENT` and `_PMD_USER` as needed.

## Control flow
Higher-level page-table allocation code calls the populate helpers when wiring a PTE page into the top-level entry. Book-E stores a translated lowmem address; other variants store physical addresses.

## Dependencies
Relies on `_PMD_PRESENT`, `_PMD_USER`, `__pmd()`, and `__pa()` supplied by the architecture pgtable headers.

## Integration points
Included by `asm/nohash/pgalloc.h` for non-64-bit builds and used by generic page-fault and mapping setup paths that need to materialize second-level tables.

## Risks
The Book-E versus non-Book-E addressing rule is critical: using the wrong representation would make the TLB miss path dereference the wrong PTE page.

## Test/build signals
Signals include successful `CONFIG_PPC32` nohash builds and runtime creation of user and kernel mappings on both Book-E and non-Book-E configurations.
