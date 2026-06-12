# Research: sources/linux/arch/x86/lib/putuser.S

## Purpose
Implements the low-level `__put_user_*` and `__put_user_nocheck_*` assembly routines used by x86 user-memory stores. These are optimized leaf helpers for 1-, 2-, 4-, and 8-byte writes.

## Important APIs/Data Structures
Exports `__put_user_1/2/4/8` and `__put_user_nocheck_1/2/4/8`. The internal `check_range` macro performs address-range validation, and `__put_user_handle_exception` is the common fault fixup target that returns `-EFAULT` in `%ecx`.

## Control Flow
Each entry validates the destination unless it is a `nocheck` variant, enables SMAP user access with `ASM_STAC`, performs the store, clears `%ecx` on success, then disables SMAP with `ASM_CLAC` and returns. Faults or range failures branch through exception-table entries into `__put_user_handle_exception`, which also clears SMAP before returning an error code.

## Dependencies
Relies on x86 ABI/macrology from `<linux/linkage.h>`, `<asm/asm.h>`, `<asm/smap.h>`, `<asm/thread_info.h>`, and exception-table helpers. The 32-bit/64-bit range behavior is split by `CONFIG_X86_64`.

## Integration Points
These functions are called from inline uaccess assembly paths that expect the nonstandard register contract documented in the header comment. Their exported symbols make them linkable from generic uaccess wrappers elsewhere in the architecture code.

## Risks
These routines are extremely ABI-sensitive: register preservation, `%ecx` return semantics, SMAP pairing, and exception-table labels must remain exact. Any mismatch can break fault recovery or silently write to kernel memory.

## Test/Build Signals
No standalone tests appear here. Build signals are the `EXPORT_SYMBOL()` entries and `_ASM_EXTABLE_UA()` registrations, which indicate objtool/assembler and the uaccess fault-fixup machinery must accept the layout.
