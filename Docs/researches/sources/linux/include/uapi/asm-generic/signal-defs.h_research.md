# Research: sources/linux/include/uapi/asm-generic/signal-defs.h

## Purpose
This header provides generic signal action flags, signal-mask operation constants, and handler pointer typedefs for architectures that use the generic signal UAPI. It is a shared contract between libc `sigaction()` wrappers, architecture signal headers, and kernel signal syscall handling.

## Important APIs and Data Structures
The main API surface is the set of `SA_*` flags: `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_UNSUPPORTED`, `SA_EXPOSE_TAGBITS`, `SA_ONSTACK`, `SA_RESTART`, `SA_NODEFER`, and `SA_RESETHAND`. Historical aliases `SA_NOMASK` and `SA_ONESHOT` map to `SA_NODEFER` and `SA_RESETHAND`.

The mask operation constants `SIG_BLOCK`, `SIG_UNBLOCK`, and `SIG_SETMASK` define operations accepted by `sigprocmask()` and `rt_sigprocmask()`. In C mode, the file defines `__signalfn_t`, `__sighandler_t`, `__restorefn_t`, and `__sigrestore_t`, plus the sentinel handler values `SIG_DFL`, `SIG_IGN`, and `SIG_ERR`.

## Control Flow
The header is entirely compile-time. Most flags are guarded with `#ifndef` so architecture headers can predefine values where historical ABIs differ. `SA_UNSUPPORTED` and `SA_EXPOSE_TAGBITS` are unconditionally assigned generic bits reserved for probing unsupported flags and exposing address tag bits in `siginfo.si_addr`.

## Dependencies
It includes `linux/compiler.h` for `__user` and `__force`. It is included by `asm-generic/signal.h` after signal set definitions, and it is expected to coexist with architecture-specific overrides that define occupied flag bits.

## Integration Points
These constants feed `struct sigaction.sa_flags`, `rt_sigaction`, signal alternate stack behavior, signal restart behavior, tagged-address fault reporting, and libc signal APIs. `SA_UNSUPPORTED` is a userspace feature-detection mechanism that relies on kernel behavior when unknown flag bits are round-tripped through `oldact`.

## Risks
Flag values are ABI. Reusing a bit already reserved by an architecture can corrupt userspace/kernel interpretation. New architectures are warned not to define obsolete `SA_RESTORER` unless their ABI requires it. Consumers must account for old kernels that did not clear unknown `sa_flags` bits.

## Test and Build Signals
Useful signals are UAPI header compile tests, architecture signal builds, libc import checks, and kernel selftests for `sigaction()` flag probing, alternate stacks, restart behavior, and tagged-address signal reporting.
