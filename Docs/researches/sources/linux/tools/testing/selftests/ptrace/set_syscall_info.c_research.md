# Research: sources/linux/tools/testing/selftests/ptrace/set_syscall_info.c

## Purpose
Kselftest harness program validating `PTRACE_SET_SYSCALL_INFO` by changing syscall-entry and syscall-exit metadata observed by the tracer/tracee pair.

## Important APIs/Data Structures
Important C entry points/helpers: `kill_tracee`, `sys_ptrace`, `check_psi_entry`, `check_psi_exit`, `set_syscall_info`. Includes: `kselftest_harness.h`, `err.h`, `fcntl.h`, `signal.h`, `asm/unistd.h`, `linux/types.h`, `linux/ptrace.h`. Defines/constants: `LOG_KILL_TRACEE`. Kernel/libc calls visible in source: `write`, `fork`.

## Control Flow
Control flow is organized by kselftest harness fixtures/tests: setup prepares kernel objects or process state, each TEST/TEST_F exercises one ABI path, and harness teardown or process exit reports the result.

## Dependencies
kselftest harness, ptrace API and tracee stop semantics.

## Integration Points
Integrated into the ptrace selftest suite and exercises tracer/tracee behavior visible through kernel ptrace requests.

## Risks
timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation against `kselftest_harness.h`; runtime signal is harness PASS/FAIL/SKIP output and process exit status.
