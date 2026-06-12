# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/x86_64/syscall.h

## Purpose
Implements FreeBSD x86_64 raw syscall overloads for zero through six arguments.

## Important APIs/Data Structures
Each overload returns `SyscallReturn`, using x86_64 syscall registers and the carry flag captured by `setc` to indicate errors.

## Control Flow
The overloads bind syscall number to `rax`, first arguments to `rdi`, `rsi`, `rdx`, and later arguments to `r10`, `r8`, and `r9`, execute `syscall`, capture return value and carry flag, then return both.

## Dependencies
It depends on common support and config macros.

## Integration Points
FreeBSD syscall wrappers call these overloads through the generic `freebsd/syscall.h` template.

## Risks
Register assignment and clobber list must match the FreeBSD x86_64 syscall ABI. Errors are not negative errno; they are indicated by carry flag.

## Test/Build Signals
Build tests should compile all arities. Runtime tests should exercise a successful syscall and a failing syscall to validate `is_error`.
