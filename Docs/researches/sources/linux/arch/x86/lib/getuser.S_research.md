# Research: sources/linux/arch/x86/lib/getuser.S

## Purpose
Implements fast low-level `__get_user_*` primitives for x86, with range-checked and nocheck variants that return both an error code and the loaded value.

## Important APIs/Data Structures
- Exports `__get_user_{1,2,4,8}` and `__get_user_nocheck_{1,2,4,8}`.
- `check_range` enforces user-pointer bounds and applies Spectre-style masking on 32-bit.
- `__get_user_handle_exception` clears access state, zeroes the output, and returns `-EFAULT`.

## Control Flow
- Checked variants validate the address, issue `STAC`, perform the faultable load via `UACCESS`, clear `%eax` on success, `CLAC`, and return.
- Nocheck variants skip the range check but insert a nospec barrier before the access.
- All faultable loads land in the shared exception handler through `_ASM_EXTABLE_UA`.

## Dependencies
- Includes export/linkage/objtool support, page/thread/runtime-const headers, `asm/smap.h`, and exception-table helpers.
- Depends on SMAP state toggling and architecture-specific user pointer limit handling.

## Integration Points
- These are the assembly backends used by higher-level user-access macros and inline assembly.
- Built into both 32-bit and 64-bit x86 library variants.

## Risks
- Calling convention is nonstandard by design; any wrapper mismatch will corrupt registers silently.
- Security-sensitive range masking and nospec barriers must remain correct to avoid speculative or bounds-bypass issues.
- Exception handler must always clear AC/SMAP state correctly on faults.

## Test/Build Signals
- Exported symbols are fundamental to user-access paths.
- Validation comes from widespread `get_user()` behavior, fault injection, and SMAP/speculation hardening tests.
