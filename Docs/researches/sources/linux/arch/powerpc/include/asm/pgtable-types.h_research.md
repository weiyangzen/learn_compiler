# Research: sources/linux/arch/powerpc/include/asm/pgtable-types.h

## Purpose
Defines the native PowerPC page-table wrapper types for configurations that do not use the big-endian stored format.

## Important APIs/data structures
- Type wrappers `pte_t`, `pmd_t`, `pud_t`, `pgd_t`, `pgprot_t`, and `real_pte_t`.
- `STRICT_MM_TYPECHECKS` enables struct-wrapped types instead of plain integers where applicable.
- Constructors/accessors `__pte()`, `pte_val()`, `__pmd()`, `pmd_val()`, `__pud()`, `pud_val()`, `__pgd()`, `pgd_val()`, `__pgprot()`, and `pgprot_val()`.
- `pte_xchg()` provides atomic exchange semantics when supported.

## Control flow
This header supplies the typed shell around raw integer page-table entries. Runtime code uses the constructors/accessors to move between typed wrappers and raw values, while atomic update paths use `pte_xchg()`.

## Dependencies
Depends on `asm/cmpxchg.h` and on `pte_basic_t` coming from the page-size headers.

## Integration points
Included by `asm/page.h` for the standard native page-table representation and used throughout the pgtable code.

## Risks
The wrapper shape varies with strict typechecking and platform width. Any inconsistency with assembly expectations or raw-entry width would ripple through the entire MM subsystem.

## Test/build signals
Signals include builds with and without strict type checks and runtime code paths performing typed and atomic PTE operations.
