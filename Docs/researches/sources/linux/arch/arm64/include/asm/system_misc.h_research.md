# Research: sources/linux/arch/arm64/include/asm/system_misc.h

## Purpose
This header declares miscellaneous arm64 fatal-error and register-dump helpers used by low-level exception and diagnostic paths.

## Important APIs/data structures
Important declarations are `die(const char *msg, struct pt_regs *regs, long err)`, `arm64_notify_die(...)`, and `__show_regs(struct pt_regs *)`.

## Control flow
There is no inline logic. The header defines the interface used by exception handlers to escalate fatal conditions, notify signal-style die paths, and print register state.

## Dependencies
It depends on linkage/compiler headers, irqflags, signal, ratelimit, reboot definitions, and the forward declarations of `struct pt_regs`, `struct siginfo`, and `struct mm_struct`.

## Integration points
Trap handlers, exception diagnostics, panic/oops code, and register-dump tooling all use these declarations. `asm/traps.h` exposes many of the call sites that eventually route here.

## Risks
These are crash-path interfaces, so implementation mismatches tend to surface only under exceptional conditions. The signatures must remain stable between callers and definitions.

## Test/build signals
Validation is mostly indirect through correct oops/panic reporting and signal injection from trap handlers. There are no local assertions.
