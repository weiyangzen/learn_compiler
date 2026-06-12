# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscall_generic.inc

## Purpose
Provides generic syscall macro and error handling definitions for platforms that use libc syscall entry points rather than architecture-specific inline assembly.

## Important APIs and Data Structures
Defines `SYSCALL(name)` to map sanitizer syscall names to platform constants, maps `internal_syscall` to `syscall` or `__syscall` for selected ABIs, and defines `internal_iserror(uptr retval, int *rverrno)`.

## Control Flow
For non-NetBSD builds, preprocessor branches select `SYS_` versus `__NR_` constants and choose the syscall function symbol. `internal_iserror` treats only `(uptr)-1` as an error and optionally copies `errno` into the caller-provided storage.

## Dependencies
The include relies on surrounding translation units to provide platform macros, syscall declarations, `errno`, and `uptr`. NetBSD skips the syscall macro definitions because it uses libc calls directly in this sanitizer code path.

## Integration Points
This file is included by sanitizer platform code that needs `internal_syscall` and `internal_iserror` without a dedicated architecture assembly shim. It must match the expected ABI behavior of callers in sanitizer common Linux/POSIX support.

## Risks
The error convention differs from Linux raw syscalls, which return negative errno values in range `-4095`; using this generic file on the wrong target would mis-detect errors. Preprocessor selection for `__syscall` handles specific 64-bit syscall ABI cases and must remain aligned with platform libc requirements.

## Test and Build Signals
Build signal is successful compilation on generic POSIX targets not using architecture-specific `.inc` files. Runtime signal is correct errno propagation for failing internal syscalls on FreeBSD, Apple, Solaris, and other generic paths.
