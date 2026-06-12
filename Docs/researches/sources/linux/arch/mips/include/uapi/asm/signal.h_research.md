# Research: sources/linux/arch/mips/include/uapi/asm/signal.h

## Purpose
Defines the MIPS user-visible signal ABI: signal numbers, `sigset_t`, `struct sigaction`, alternate-stack types, and the MIPS-specific `SA_*` flag layout.

## Important APIs/Data Structures
Important items are `_NSIG`, `_NSIG_WORDS`, `sigset_t`, `old_sigset_t`, the numbered `SIG*` constants, `SA_*` masks, `struct sigaction`, and `stack_t` / `struct sigaltstack`.

## Control Flow
This header establishes the raw numbering and bit widths first, aliases legacy names such as `SIGCLD`, then imports generic handler typedefs from `asm-generic/signal-defs.h`, and finally exposes the user ABI structures.

## Dependencies
Depends on `linux/types.h` plus `asm-generic/signal-defs.h`. It is also coupled to `sigcontext`, `ucontext`, signal frame code, libc wrappers, and any ptrace or seccomp path that reasons about signal masks and handlers.

## Integration Points
Used by user space and kernel signal entry/return code, by the UAPI `ucontext` definition, and by libc implementations that must match the MIPS flag bits and struct field ordering exactly.

## Risks
This file is pure ABI surface, so field reordering or flag reuse would break existing binaries. The preserved hole for removed `SA_RESTORER` support is intentional and reusing that bit would silently corrupt old assumptions.

## Test/Build Signals
Primary signals are successful export through kernel headers and compatibility with userspace builds. Runtime confidence comes from signal delivery, `sigaltstack`, and sigmask regression tests rather than local build output.
