# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscall_linux_aarch64.inc

## Purpose
Implements raw Linux syscall dispatch for AArch64 sanitizer runtimes. It avoids libc wrappers and preserves sanitizer control over errno handling.

## Important APIs and Data Structures
Defines `SYSCALL(name)` as `__NR_name`, overloads `__internal_syscall` for zero through six arguments, dispatches the variadic `internal_syscall(...)` macro by argument count, and defines `internal_iserror`.

## Control Flow
Each overload places the syscall number in `x8`, arguments in `x0` through `x5`, executes `svc 0`, and returns `x0`. Preprocessor argument-count helpers route calls to the right overload. `internal_iserror` interprets unsigned return values in the Linux error range as failures and returns `-retval` through the optional errno pointer.

## Dependencies
The file assumes AArch64 register names, Linux `__NR_*` syscall numbers, GCC/Clang local register variables, and sanitizer integer typedefs. It is included in a context that supplies platform guards and common definitions.

## Integration Points
Internal sanitizer OS code calls `internal_syscall(SYSCALL(name), ...)` for low-level operations that must work in restricted runtime contexts. The error helper feeds callers that need errno-like results without modifying global `errno`.

## Risks
Register constraints and argument casts are ABI-critical; mistakes can corrupt syscall arguments or results. Only six arguments are supported, so seven-argument syscalls would need a new path. The unsigned error-range check must match Linux kernel conventions.

## Test and Build Signals
AArch64 Linux compiler-rt builds validate inline assembly syntax. Runtime signals include sanitizer startup, mmap, futex, file, and thread operations on AArch64, plus negative tests for failing syscalls returning the expected internal errno.
