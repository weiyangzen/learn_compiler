# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/exit.cpp

## Purpose
Implements FreeBSD `internal::exit` using the raw `SYS_exit` syscall.

## Important APIs/Data Structures
The file defines `internal::exit(int status)` and calls `syscall_impl(SYS_exit, status)`.

## Control Flow
The function loops forever issuing the exit syscall. On x86 it is marked `no_stack_protector` because TLS may be torn down before exit.

## Dependencies
It depends on FreeBSD `syscall.h`, common support, config macros, and `<sys/syscall.h>`.

## Integration Points
FreeBSD libc exit paths use this OS utility implementation.

## Risks
The no-stack-protector condition is important for x86 teardown paths. If the syscall unexpectedly returns, the loop repeats indefinitely.

## Test/Build Signals
Subprocess tests should verify exit status. x86 builds should confirm the no-stack-protector attribute is accepted.
