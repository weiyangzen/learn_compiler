# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall.h

## Purpose
Selects FreeBSD architecture-specific syscall implementations and defines a common syscall return convention.

## Important APIs/Data Structures
It defines `SyscallReturn { long value; bool is_error; }` and a templated `syscall_impl` wrapper accepting up to six arguments.

## Control Flow
Architecture macros include the matching syscall header for i386, x86_64, AArch64, ARM, or RISC-V. The template casts arguments to long and delegates to the included overloads.

## Dependencies
It depends on common support, config macros, and architecture property macros.

## Integration Points
FreeBSD syscall wrappers use this file to issue syscalls and convert carry/error state into `ErrorOr`.

## Risks
Unsupported architectures may compile without including an implementation until calls fail. Callers must interpret `SyscallReturn::is_error` instead of Linux-style negative errno returns.

## Test/Build Signals
Architecture build tests should compile every supported arity. Wrapper tests should verify carry-flag error handling maps to `ErrorOr`.
