# Research: sources/linux/arch/hexagon/include/uapi/asm/sigcontext.h

## Purpose
This UAPI header defines the user-visible signal context record for Hexagon. It is the contract that lets the kernel serialize interrupted CPU state into a signal frame and later reconstruct that state during `rt_sigreturn`.

## Important APIs/Data Structures
The core declaration is `struct sigcontext`, which currently contains a single `struct user_regs_struct sc_regs` member and is explicitly aligned to 8 bytes. The comment states that new fields must only be appended, which makes the structure an ABI growth point rather than a freely mutable internal type.

## Control Flow
The file itself has no executable flow, but it sits in the signal-delivery path as the storage format copied to and from user memory. Its append-only rule is important because `kernel/signal.c` builds and restores this structure in place.

## Dependencies
It depends directly on `<asm/user.h>` for `struct user_regs_struct`. That means the signal ABI inherits any register-order or size assumptions defined by the user-register dump layout.

## Integration Points
`kernel/signal.c` is the direct integration point because `setup_sigcontext` and `restore_sigcontext` populate and consume this layout. Debuggers and libc also depend on the exact shape when inspecting or unwinding interrupted user contexts.

## Risks
Any non-append layout change is ABI-breaking for signal handlers, crash dump tooling, and ptrace-like consumers. Because the struct wraps another architecture-specific register struct, subtle breakage can come from `user.h` drift even if this file is not edited.

## Test/Build Signals
Compile-time coverage is indirect through signal code that includes this header. Runtime regressions would surface as bad `sigreturn`, corrupted user registers after a handler runs, or incompatible userspace tooling expectations.
