# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscall_linux_arm.inc

## Purpose
This file provides raw Linux syscall wrappers for 32-bit ARM so sanitizer runtimes can bypass libc and execute syscalls directly.

## Important APIs/Data Structures
- `SYSCALL(name)` macro to `__NR_name`.
- `__internal_syscall(...)` overload set for 0 through 6 arguments using ARM integer registers.
- Variadic dispatch macros that implement the public `internal_syscall(...)`.
- `internal_iserror(...)` for Linux negative-return error decoding.

## Control Flow
- The syscall number is loaded into `r7` and arguments into `r0` through `r5`.
- Each overload issues `swi #0` and returns the resulting `r0`.
- The variadic macro dispatcher selects the matching overload based on argument count.
- Error decoding treats raw returns above or equal to `(uptr)-4095` as encoded errno values.

## Dependencies
- ARM inline assembly with named register variables.
- Linux syscall number definitions and sanitizer core integer types.

## Integration Points
- Used by sanitizer low-level runtime code in environments where libc wrappers are undesirable or unavailable.
- Mirrors the interface shape used by other Linux architecture include files, allowing common call sites to stay architecture-agnostic.

## Risks
- ARM EABI syscall conventions must remain correct; register drift or toolchain incompatibilities would be catastrophic.
- Raw-kernel error returns can be misinterpreted if callers assume libc semantics.

## Test/Build Signals
- The explicit `swi #0` path is the key platform signal.
- The near-identical structure to AArch64 and other ports suggests testing is primarily via platform sanitizer runtime execution rather than isolated unit tests.
