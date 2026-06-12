# Research: sources/linux/arch/powerpc/include/asm/nohash/64/pgtable-4k.h

## Purpose
Defines the four-level nohash page-table geometry for 64-bit PowerPC when Linux uses 4K software pages.

## Important APIs/data structures
- Geometry macros `PTE_INDEX_SIZE`, `PMD_INDEX_SIZE`, `PUD_INDEX_SIZE`, `PGD_INDEX_SIZE`, `PMD_SHIFT`, `PUD_SHIFT`, and `PGDIR_SHIFT` define the walk shape.
- `PTRS_PER_*` and `*_TABLE_SIZE` describe table density.
- `p4d_none()`, `p4d_bad()`, `p4d_present()`, `p4d_pgtable()`, `p4d_clear()`, `p4d_pte()`, and `pte_p4d()` expose the extra level.
- `remap_4k_pfn()` aliases to `remap_pfn_range()` for 4K configurations.

## Control flow
This header is configuration data plus small accessors. Runtime walkers use the shift/mask constants to descend levels, while allocators and remap code use the helper macros to populate and expose P4D entries.

## Dependencies
Depends on `asm-generic/pgtable-nop4d.h`, generic `struct page`, and the surrounding pgtable type definitions.

## Integration points
Included by `asm/nohash/64/pgtable.h` to establish address-space geometry for all nohash 64-bit paging code.

## Risks
Every cache index and shift constant must stay synchronized with actual PTE/PMD/PUD/PGD object sizes. A mismatch would break address decoding across the whole MM subsystem.

## Test/build signals
Signals include `CONFIG_PPC64` nohash 4K builds, successful multi-level walks, and correctness of remap paths using `remap_4k_pfn()`.
