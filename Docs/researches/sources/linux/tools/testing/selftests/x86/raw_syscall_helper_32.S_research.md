# Research: sources/linux/tools/testing/selftests/x86/raw_syscall_helper_32.S

## Purpose
Provides 32-bit assembly syscall entry helpers used by x86 ptrace syscall tests to issue controlled compat syscalls.

## Important APIs/Data Structures
Exports `sys32_helper` and `int80_and_ret`; the helper loads syscall number/arguments from `struct syscall_args32`-compatible memory and invokes `int $0x80` before returning through a supplied continuation.

## Control Flow
Callers pass a pointer to saved syscall arguments and a return target. The assembly moves values into 32-bit syscall registers, performs the raw interrupt syscall, preserves the observable register state expected by the C tracer, and returns.

## Dependencies
Depends on i386 calling conventions, the C layout in `ptrace_syscall.c`, and assembler support for 32-bit mode objects.

## Integration Points
Bridges C ptrace tests with exact compat syscall register setup that libc wrappers cannot guarantee.

## Risks
Register ordering, stack alignment, or object format mismatches will invalidate ptrace observations; the file is only meaningful when built for 32-bit compat support.

## Test/Build Signals
Build success demonstrates the assembler accepted the compat object; runtime success is observed through `ptrace_syscall.c` register and restart checks.
