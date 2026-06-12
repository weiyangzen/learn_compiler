# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/aarch64/syscall.h

## Purpose
Implements inline Linux AArch64 raw syscall overloads for zero through six arguments.

## Important APIs/Data Structures
It defines register macros binding syscall number to x8 and arguments to x0-x5, plus overloads of `syscall_impl` returning long.

## Control Flow
Each overload sets fixed registers, executes `svc 0`, and returns x0 as the raw Linux syscall result.

## Dependencies
It depends on common support and config macros.

## Integration Points
Linux generic `syscall.h` uses these overloads for AArch64; Linux OSUtil exit, fcntl, File, and auxv code call the typed wrapper built on top.

## Risks
Linux syscalls report errors as negative return values; this header does not translate them. Register constraints must match the AArch64 Linux ABI.

## Test/Build Signals
Build tests should compile all syscall arities. Runtime smoke tests should verify a successful syscall and an expected negative errno failure.
