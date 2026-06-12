# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/arm/syscall.h

## Purpose
Implements inline Linux ARM raw syscall overloads for zero through six arguments, with special handling for Thumb mode.

## Important APIs/Data Structures
It defines register macros binding syscall number to r7 and arguments to r0-r5, `SYSCALL_INSTR`, and overloads of `syscall_impl` returning long.

## Control Flow
In ARM mode, the syscall number lives in register r7 and `svc 0` is emitted directly. In Thumb mode, inline assembly saves r7 to a temporary, moves the syscall number into r7, executes `svc #0`, and restores r7. Each overload returns r0.

## Dependencies
It depends on common support and config macros.

## Integration Points
Linux syscall wrappers and OSUtil functions use this implementation on ARM targets.

## Risks
Thumb mode r7 preservation is essential because r7 may be used as a frame pointer. Errors are raw negative Linux returns and are not translated here. Register constraints must remain compatible with compiler ABI expectations.

## Test/Build Signals
Build tests should compile ARM and Thumb modes for all arities. Runtime smoke tests should verify success and negative errno returns.
