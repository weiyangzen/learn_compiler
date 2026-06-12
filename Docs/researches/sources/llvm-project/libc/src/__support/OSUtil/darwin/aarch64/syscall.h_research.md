# Research: sources/llvm-project/libc/src/__support/OSUtil/darwin/aarch64/syscall.h

## Purpose
Implements inline Darwin AArch64 syscall wrappers for zero through six arguments.

## Important APIs/Data Structures
It defines register declaration and constraint macros for x16 syscall number and x0-x5 arguments, `SYSCALL_INSTR`, and overloads of `syscall_impl`.

## Control Flow
Each overload binds syscall number and arguments to fixed registers, executes `svc 0x80`, and returns x0.

## Dependencies
It depends on common support and config macros.

## Integration Points
Darwin generic `syscall.h`, `exit.cpp`, and `io.h` use these overloads to issue raw syscalls.

## Risks
Register constraints must match Darwin ARM64 syscall ABI. Error translation is not handled here; callers receive raw return values.

## Test/Build Signals
Architecture build tests should compile every arity. Runtime smoke tests can call benign syscalls through the templated wrapper.
