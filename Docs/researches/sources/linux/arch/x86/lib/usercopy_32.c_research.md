# Research: sources/linux/arch/x86/lib/usercopy_32.c

## Purpose
Contains the non-inlined 32-bit x86 usercopy and clear-user implementations, including optional Intel-tuned bulk-copy routines and a non-temporal inatomic copy path.

## Important APIs/Data Structures
Exports `clear_user()`, `__clear_user()`, `__copy_user_ll()`, and `copy_from_user_inatomic_nontemporal()`. Under `CONFIG_X86_INTEL_USERCOPY` it also defines the global `movsl_mask` and internal helpers `__copy_user_intel()` and `__copy_user_intel_nocache()`.

## Control Flow
`clear_user()` and `__clear_user()` run a `rep stosl/stosb` sequence behind fault fixups and return the uncopied byte count. `__copy_user_ll()` opens a user-access window, chooses either the generic `__copy_user` macro or the Intel-specialized path based on alignment heuristics, and closes user access. The non-temporal path chooses `movnti`-based copying for large copies when the CPU supports SSE2.

## Dependencies
Depends on `<linux/uaccess.h>`, x86 asm helpers, exception-table fixup types like `EX_TYPE_UCOPY_LEN4`, SMAP/open-coded user-access primitives, and CPU-feature checks.

## Integration Points
These are core architecture back ends for higher-level copy_to/from_user wrappers on 32-bit x86. The Intel-tuned path integrates with configuration and boot-time tuning via `movsl_mask`.

## Risks
The fault-fixup arithmetic is subtle: return values are remaining bytes, not errno, and must stay correct across many labeled instructions. The Intel-optimized paths also depend on alignment and CPU behavior, so regressions could be data-corruption or machine-check class bugs rather than clean failures.

## Test/Build Signals
No standalone tests appear here. Build signals include `CONFIG_X86_INTEL_USERCOPY`, `static_cpu_has(X86_FEATURE_XMM2)`, and exported low-level copy symbols that other uaccess code expects to resolve.
