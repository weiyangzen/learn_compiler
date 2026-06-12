# Research: sources/linux/arch/powerpc/include/asm/pgtable-be-types.h

## Purpose
Defines big-endian page-table wrapper types and atomic exchange helpers for configurations that store PTE/PMD/PUD/PGD entries in big-endian format.

## Important APIs/data structures
- Wrapped types `pte_t`, `pmd_t`, `pud_t`, `pgd_t`, `pgprot_t`, and `real_pte_t`.
- Constructors/accessors `__pte()`, `__pte_raw()`, `pte_val()`, `pte_raw()`, and the equivalent `pmd`/`pud`/`pgd` helpers handle endian conversion.
- `pte_xchg()` and `pmd_xchg()` provide atomic compare-and-exchange style updates.

## Control flow
Runtime code builds entries in CPU endianness, stores them through conversion helpers, and reads them back through matching accessors. Atomic update paths use `cmpxchg` on the wrapped raw fields.

## Dependencies
Depends on `asm/cmpxchg.h` and CPU endian conversion helpers like `cpu_to_be64()`/`be64_to_cpu()`.

## Integration points
Included by `asm/page.h` for platforms that use big-endian page-table storage and by any code that needs typed/atomic access to page-table entries.

## Risks
Endian conversion bugs here affect every page-table read and write. The distinction between cooked and raw constructors must stay clear.

## Test/build signals
Signals include successful big-endian page-table builds and runtime atomic PTE/PMD update paths.
