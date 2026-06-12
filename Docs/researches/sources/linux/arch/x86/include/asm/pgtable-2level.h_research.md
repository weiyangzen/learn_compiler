# Research: sources/linux/arch/x86/include/asm/pgtable-2level.h

## Purpose
Implements the 32-bit non-PAE page-table operations and swap-entry encoding rules for classic two-level x86 paging.

## Important APIs/Data Structures
- `native_set_pte()`, `native_set_pmd()`, `native_pte_clear()`, and the `native_*_get_and_clear()` helpers define how 32-bit non-PAE entries are updated or atomically cleared.
- `pte_ERROR()` and `pgd_ERROR()` provide diagnostic formatting tailored to the 32-bit entry layout.
- The `__swp_*` macros define the swap-entry format used when a PTE is non-present, including the 5-bit swap type and the use of `_PAGE_PSE` as the exclusive marker.
- `protnone_mask()`, `flip_protnone_guard()`, and `__pte_needs_invert()` are explicitly trivial here because two-level paging never uses inverted PFNs for PROT_NONE.

## Control Flow
The code path is simple compared with PAE: most setters are plain stores, SMP get-and-clear helpers use `xchg()`, and swap encoding is a direct bitfield mapping without PFN inversion logic.

## Dependencies
- Includes: none.
- Configuration gates visible in this header: `CONFIG_SMP`.
- Callable surface visible from this header includes `native_set_pte`, `native_set_pmd`, `__pte`, `__pmd`, `__pud`.

## Integration Points
- Selected by `pgtable_32.h` when `CONFIG_X86_PAE=n` and consumed by common x86 `pgtable.h` helpers.

## Risks
- Even though the implementation is straightforward, the swap-entry bit layout is ABI with the rest of MM and must remain aligned with generic swap handling.
- Assuming PROT_NONE inversion exists here would be a functional bug; the explicit no-op helpers document that distinction.

## Test/Build Signals
- Coverage should include 32-bit non-PAE builds and swap-heavy MM tests.
