# Research: sources/linux/tools/testing/selftests/x86/syscall_numbering.c

## Purpose
Validates syscall number namespaces for x86-64, x32, and common syscalls, including behavior under ptrace syscall-number rewriting.

## Important APIs/Data Structures
Defines syscall number macros, `struct ptrace_pass`, `struct shared`, probing helpers `probe_syscall()`, `check_zero()`, `check_enosys()`, x32/common test functions, tracee/tracer functions, and `mess_with_syscall()`.

## Control Flow
Direct tests probe selected syscall numbers and compare success or `ENOSYS` against expected ABI availability. The ptrace phase forks a tracee, rewrites syscall numbers at stops, and verifies that kernel dispatch and reported numbering remain consistent across ABI ranges.

## Dependencies
Uses `syscall()`, ptrace, fork/wait, shared memory or shared state, file/syscall headers, errno, and x86 syscall numbering conventions.

## Integration Points
Covers the x86 syscall table ABI, x32 enablement, and ptrace-visible syscall numbering contracts used by tracers and seccomp-like tools.

## Risks
Kernel config may disable x32, making skip logic essential; ptrace ordering and host libc syscall constants can affect expected results.

## Test/Build Signals
Pass requires expected return values for direct probes and successful ptrace rewrite checks; failures identify the syscall number family that diverged.
