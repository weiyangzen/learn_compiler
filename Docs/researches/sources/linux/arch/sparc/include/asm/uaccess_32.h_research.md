# Research: sources/linux/arch/sparc/include/asm/uaccess_32.h

## Purpose
SPARC32 user-copy and user-access primitives, including typed `get_user`/`put_user` macros.

## Important APIs/Data Structures
- Key macros/constants: `put_user`, `get_user`, `__put_user`, `__get_user`, `__m`, `__put_user_check`, `__put_user_nocheck`, `__put_user_asm`, and 5 more.
- Exported or inline entry points: `__chk_user_ptr`, `__put_user_check`, `__get_user_check`, `__put_user_asm`, `__put_user_bad`, `__get_user_asm`, `__get_user_bad`, `__copy_user`, and 2 more.
- Important data structures/types: `__large_struct`.

## Control Flow
The user-access path starts with address-range validation, then dispatches to width-specific load/store or block-copy helpers. Faults are expected to be converted into `-EFAULT`/short-copy style results through exception-table aware helper routines instead of unwinding through generic trap handling.

## Dependencies
- Direct includes: `<linux/compiler.h>`, `<linux/string.h>`, `<asm/processor.h>`, `<asm-generic/access_ok.h>`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.

## Integration Points
It is the architecture leaf used by generic copy_to_user/copy_from_user style call sites and by syscall implementations that dereference user pointers.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- Incorrect bounds handling would turn directly into kernel/user memory corruption or spurious `-EFAULT` returns.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface. `__must_check` annotations indicate that static analysis and warning-clean builds should catch at least some misuse.
