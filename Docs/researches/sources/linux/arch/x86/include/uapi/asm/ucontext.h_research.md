# Research: sources/linux/arch/x86/include/uapi/asm/ucontext.h

## Purpose
Defines x86-specific `ucontext_t` flags used around signal frame restoration and xstate handling.

## Important APIs/Data Structures
The local interfaces are `UC_FP_XSTATE`, `UC_SIGCONTEXT_SS`, and `UC_STRICT_RESTORE_SS` after inclusion of `<asm-generic/ucontext.h>`.

## Control Flow
When signal contexts are created or restored, these flags tell userspace and the kernel whether xstate is present and how strictly the stack-segment field should be interpreted.

## Dependencies
Depends on `asm-generic/ucontext.h` and conceptually pairs with `sigcontext.h` and `signal.h`.

## Integration Points
Extends generic ucontext handling with x86-specific restoration semantics.

## Risks
Flag misinterpretation can affect signal return correctness, especially around xstate-aware restorations or compat stack-segment handling.

## Test/Build Signals
Build signal is libc/runtime inclusion. Runtime signal is correct signal context save/restore behavior.
