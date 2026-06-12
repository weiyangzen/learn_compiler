# Research: sources/linux/arch/arm64/include/asm/trans_pgd.h

## Purpose
This header declares helpers for building temporary page-global-directory copies and idmaps, mainly for transition code such as EL2 vector setup or other special translation contexts.

## Important APIs/data structures
The key type is `struct trans_pgd_info`, which holds a single-page allocator callback and opaque argument. Important functions are `trans_pgd_create_copy()`, `trans_pgd_idmap_page()`, `trans_pgd_copy_el2_vectors()`, and the exported symbol `trans_pgd_stub_vectors[]`.

## Control flow
There is no inline runtime logic, but the comments define the allocator contract clearly: `trans_alloc_page()` must return exactly one zeroed page, and failures propagate as `-ENOMEM` from the declared helpers.

## Dependencies
It depends on `linux/bits.h`, `linux/types.h`, and `asm/pgtable-types.h`.

## Integration points
Low-level transition code that needs a temporary PGD copy or a one-page idmap uses these declarations. The EL2 vector-copy helper shows integration with virtualization or exception-level transition code.

## Risks
The allocator contract is strict. Returning non-zeroed or multi-page memory would break page-table assumptions in the implementation. These helpers likely operate in delicate transition contexts where normal MM services may not be available.

## Test/build signals
Validation comes from successful temporary idmap creation and EL2 vector relocation in the code paths that use these helpers. Link-time resolution of `trans_pgd_stub_vectors` is another basic signal.
