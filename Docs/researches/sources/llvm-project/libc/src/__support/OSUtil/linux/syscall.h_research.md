# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/syscall.h

## Purpose
This header is the generic Linux syscall facade. It selects the architecture-specific inline assembly implementation and exposes typed raw and checked syscall helpers for the rest of LLVM libc support code.

## Important APIs/Data Structures
Important APIs are `template <typename R, typename... Ts> syscall_impl(long, Ts...)`, `linux_syscalls::MAX_ERRNO`, and `linux_syscalls::syscall_checked`. `ErrorOr<R>` is the central result type.

## Control Flow
Control flow first dispatches at compile time through architecture macros to include the correct `syscall_impl(long, ...)` overloads. The typed template casts arguments to long, calls the raw implementation, and `syscall_checked` converts Linux negative errno ranges into `Error` values.

## Dependencies
Dependencies are visible through includes: libc support headers "src/__support/CPP/bit.h", "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h", "src/__support/macros/optimization.h" ....

## Integration Points
Integration point is every Linux syscall wrapper in `linux_syscalls`, plus low-level utility code such as stderr writes and sysinfo probing.

## Risks
Risks: only up to six syscall arguments are supported; error checking is inappropriate for syscalls that cannot fail; architecture macro selection must be complete for every supported target.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
