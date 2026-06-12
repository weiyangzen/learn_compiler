# Research: sources/linux/tools/testing/selftests/ptrace/get_syscall_info.c

## Purpose
Kselftest harness program validating `PTRACE_GET_SYSCALL_INFO` contents across syscall-entry and syscall-exit stops.

## Important APIs/Data Structures
Important C entry points/helpers: `kill_tracee`, `sys_ptrace`, `get_syscall_info`. Includes: `kselftest_harness.h`, `err.h`, `signal.h`, `asm/unistd.h`, `linux/ptrace.h`. Defines/constants: `LOG_KILL_TRACEE`. Kernel/libc calls visible in source: `fork`.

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
