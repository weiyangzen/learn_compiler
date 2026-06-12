# Research: sources/linux/arch/arm64/include/asm/pgtable-types.h

## Purpose
This header gives arm64 page-table entries strong C types instead of exposing raw `u64` values everywhere. It establishes the typed wrappers that the rest of the MM code uses for PTE, PMD, PUD, P4D, PGD, and protection values.

## Important APIs/data structures
The central type is `ptdesc_t`, with aliases `pteval_t`, `pmdval_t`, `pudval_t`, `p4dval_t`, and `pgdval_t`. Wrapper structs `pte_t`, `pmd_t`, `pud_t`, `p4d_t`, `pgd_t`, and `pgprot_t` are paired with access/construction macros such as `pte_val()`, `__pte()`, `pmd_val()`, and `__pgprot()`. Depending on `CONFIG_PGTABLE_LEVELS`, the header pulls in generic folded-level helpers from `pgtable-nopmd.h`, `pgtable-nopud.h`, or `pgtable-nop4d.h`.

## Control flow
There is no runtime flow. The only branching is compile-time selection of which intermediate levels exist on the build target. That compile-time folding is what lets higher-level code write against a generic page-table API even when arm64 builds with fewer levels.

## Dependencies
It depends only on `asm/types.h` for the underlying integer types and on the asm-generic no-op page-table headers chosen by `CONFIG_PGTABLE_LEVELS`.

## Integration points
Nearly every arm64 MM header depends on these wrapper types, especially `asm/pgtable-prot.h`, `asm/pgtable.h`, stage-2/KVM page-table helpers, and TLB code. The wrappers are also important for type-checking in common MM code, because they distinguish a page-table entry from a protection value even though both are represented by the same underlying integer width.

## Risks
This header is small but foundational. Any mismatch between wrapper layout and the expectations of later `*_val()`/`__*()` conversions would break the entire MM stack. The level-folding includes must match `CONFIG_PGTABLE_LEVELS` exactly, or higher-level generic page-table code will see the wrong intermediate-level contract.

## Test/build signals
Validation is mostly compile-time: successful builds across multiple `CONFIG_PGTABLE_LEVELS` combinations prove the folding path is wired correctly. Runtime validation is indirect through all page-table operations using these wrappers. Because there are no runtime checks here, integration bugs manifest as widespread compilation or MM breakage rather than isolated failures.
