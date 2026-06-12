# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/exit.cpp

## Purpose
Implements Linux `internal::exit` using raw exit syscalls.

## Important APIs/Data Structures
The file defines `internal::exit(int status)` and calls `SYS_exit_group` followed by `SYS_exit` in an infinite loop.

## Control Flow
The function repeatedly attempts to terminate the whole process with `exit_group`, then the current thread/process with `exit`, satisfying noreturn even if a syscall returns.

## Dependencies
It depends on Linux `syscall.h`, common support, config macros, and syscall numbers.

## Integration Points
Linux libc exit paths use this OSUtil implementation.

## Risks
On x86 it is marked `no_stack_protector` because TLS may be unavailable during teardown. If both syscalls fail repeatedly, the function spins forever.

## Test/Build Signals
Subprocess tests should verify process exit status. x86 builds should validate no-stack-protector attribute acceptance.
