# Research: sources/linux/arch/x86/include/asm/uaccess_32.h

## Purpose
Provides the 32-bit x86 raw block usercopy backend declarations and small wrappers that `asm/uaccess.h` uses on `CONFIG_X86_32`.

## Important APIs/Data Structures
The core low-level entry points are `__copy_user_ll()` and `__copy_from_user_ll_nocache_nozero()`. Public helpers here are `raw_copy_to_user()`, `raw_copy_from_user()`, `copy_from_user_inatomic_nontemporal()`, `clear_user()`, and `__clear_user()`.

## Control Flow
The flow is intentionally thin: `raw_copy_to_user()` and `raw_copy_from_user()` directly forward to `__copy_user_ll()`, coercing user pointers through `__force` casts. Higher layers in `uaccess.h` provide access checks and fault-handling policy around these raw copy primitives.

## Dependencies
It depends on `linux/string.h`, `asm/asm.h`, and `asm/page.h`, plus external assembly implementations of the declared copy and clear routines.

## Integration Points
This header is only used via `asm/uaccess.h` on 32-bit x86 builds. Kernel subsystems invoking generic copy-to/from-user APIs reach this layer indirectly when the architecture resolves to the 32-bit raw copy routines.

## Risks
Because the wrappers are so thin, correctness depends almost entirely on the external assembly implementations and on higher layers to enforce permission and faulting rules. The `nocache_nozero` helper name also signals special semantics that callers must understand, since it differs from the usual zero-on-fault usercopy expectations.

## Test/Build Signals
`CONFIG_X86_32` is the main build signal. Runtime signal would come from successful scalar and bulk usercopy tests on 32-bit kernels, especially fault paths, inatomic copies, and `clear_user()` behavior.
