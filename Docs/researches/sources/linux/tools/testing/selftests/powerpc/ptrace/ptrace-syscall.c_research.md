# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-syscall.c

## Purpose
Verifies PTRACE_SYSEMU, GETREGS, SETREGS, and syscall restart behavior on PowerPC register conventions. This file has 228 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `wait_trap`, `test_ptrace_syscall_restart`, `ptrace_syscall`, `main`. Data structures: `pt_regs`. Key macros/constants: `_GNU_SOURCE`, `user_syscall_nr`, `user_arg0`, `user_arg1`, `user_arg2`, `user_arg3`, `user_arg4`, `user_arg5`, `user_ip`, `PTRACE_SYSEMU`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; stops the tracee and performs ptrace register or breakpoint operations before resuming it; installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `sys/ptrace.h`, `sys/types.h`, `sys/wait.h`, `sys/syscall.h`, `sys/user.h`, `unistd.h`, `errno.h`, `stddef.h`, `stdio.h`, `err.h`, `string.h`, `sys/auxv.h`. Additional dependencies: PowerPC ptrace regsets and the local `utils`/register helper layer.

## Integration Points
Integrates with the PowerPC kselftest ptrace suite, kernel ptrace regset implementations, and child/parent synchronization patterns used to observe live or checkpointed register state.

## Risks
ptrace behavior is sensitive to exact stop state, regset sizes, and PowerPC kernel feature support; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case.
