# Research: sources/linux/arch/x86/include/asm/pgtable-3level.h

## Purpose
Implements the PAE three-level x86 page-table update rules, including 64-bit entry atomicity, swap-entry encoding, and PROT_NONE inversion support.

## Important APIs/Data Structures
- `native_set_pte()`, `native_set_pte_atomic()`, `native_set_pmd()`, and `native_set_pud()` define the ordered and/or atomic update rules for split 64-bit entries on 32-bit PAE hardware.
- `pxx_xchg64()` centralizes the cmpxchg64 loop used to update or clear 64-bit entries safely.
- `pmdp_establish()` contains a specialized fast path for non-present PMDs where a full 64-bit cmpxchg is unnecessary, otherwise falling back to the atomic exchange helper.
- The `__swp_*` and `__pteval_swp_*` macros define the 32-bit-generic to 64-bit-arch swap-entry translation, and the file includes `pgtable-invert.h` to support inverted PFNs for PROT_NONE encodings.

## Control Flow
This mode has real ordering logic. Present PTEs are written high-half then low-half with a barrier so hardware never observes a half-valid mapping; clears do the reverse. SMP get-and-clear helpers use 64-bit atomic exchange loops, and PAE swap encoding shifts through an intermediate representation before landing in a 64-bit PTE.

## Dependencies
- Includes: `<asm/pgtable-invert.h>`.
- Configuration gates visible in this header: `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`, `CONFIG_SMP`.
- Callable surface visible from this header includes `WRITE_ONCE`, `smp_wmb`, `WRITE_ONCE`, `pxx_xchg64`, `pxx_xchg64`, `pxx_xchg64`, `WRITE_ONCE`, `smp_wmb`, `WRITE_ONCE`, `WRITE_ONCE`, ....

## Integration Points
- Selected by `pgtable_32.h` and `pgtable_32_types.h` when `CONFIG_X86_PAE=y`.
- Feeds common `pgtable.h` helpers that assume PROT_NONE inversion exists in PAE and x86-64 modes.

## Risks
- Update ordering is hardware-visible here. Weakening the write barriers or changing half-write order can let CPUs consume transiently inconsistent PTEs.
- Swap encoding spans both 32-bit generic MM and 64-bit on-wire PTE format; errors are easy to make and hard to debug.

## Test/Build Signals
- Coverage should include 32-bit PAE SMP builds, swap/migration paths, and transparent hugepage cases that exercise `pmdp_establish()`.
