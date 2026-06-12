# Research: sources/linux/tools/include/nolibc/sys/syscall.h

## Purpose

`sys/syscall.h` exposes a generic nolibc `syscall()` macro for callers that need direct syscall access.

## Important APIs and Data Structures

Important macros are `___nolibc_syscall_narg()`, `__nolibc_syscall_narg()`, `__nolibc_syscall()`, `__nolibc_syscall_n()`, `_syscall(...)`, and `syscall(...)`.

## Control Flow

Preprocessor argument counting selects the matching `__nolibc_syscall0()` through `__nolibc_syscall6()` architecture macro. The public `syscall()` macro wraps `_syscall()` in `__sysret()`.

## Dependencies

The header includes `../nolibc.h` and relies on `arch.h` having supplied all `__nolibc_syscallN()` macros plus `sys.h` for `__sysret()`.

## Integration Points

It is included by `nolibc.h` and gives applications an escape hatch when no dedicated nolibc wrapper exists.

## Risks

Argument counting only supports up to six syscall arguments and type checking is minimal because this is macro-based. Pointer-returning syscalls may not be safely represented by the generic `__sysret()` path.

## Test and Build Signals

Signals include direct `syscall(__NR_getpid)` tests, argument-count tests for multiple arities, failure errno checks, and builds on every architecture syscall macro implementation.
