# Research: sources/linux/arch/sparc/include/asm/uaccess_64.h

## Purpose
SPARC64 user-copy and user-access primitives with range checking, fault stubs, and string helpers.

## Important APIs/Data Structures
- Key macros/constants: `__range_not_ok`, `put_user`, `get_user`, `__put_user`, `__get_user`, `__m`, `__put_kernel_nofault`, `__put_kernel_asm`, and 9 more.
- Exported or inline entry points: `__chk_user_ptr`, `__chk_range_not_ok`, `__retl_efault`, `__put_user_nocheck`, `__get_user_nocheck`, `__put_kernel_asm`, `__put_user_bad`, `__put_user_asm`, and 5 more.
- Important data structures/types: `__large_struct`, `pt_regs`.

## Control Flow
The user-access path starts with address-range validation, then dispatches to width-specific load/store or block-copy helpers. Faults are expected to be converted into `-EFAULT`/short-copy style results through exception-table aware helper routines instead of unwinding through generic trap handling.

## Dependencies
- Direct includes: `<linux/compiler.h>`, `<linux/string.h>`, `<linux/mm_types.h>`, `<asm/asi.h>`, `<asm/spitfire.h>`, `<asm/pgtable.h>`, `<asm/processor.h>`, `<asm-generic/access_ok.h>`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.

## Integration Points
It integrates with page-table address validation, exception tables, and the usercopy/string helper surfaces used all over the syscall layer.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- Incorrect bounds handling would turn directly into kernel/user memory corruption or spurious `-EFAULT` returns.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface. `__must_check` annotations indicate that static analysis and warning-clean builds should catch at least some misuse.
