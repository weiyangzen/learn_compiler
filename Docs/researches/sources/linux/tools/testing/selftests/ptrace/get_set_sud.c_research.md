# Research: sources/linux/tools/testing/selftests/ptrace/get_set_sud.c

## Purpose
Ptrace selftest for getting and setting syscall user dispatch configuration through ptrace requests.

## Important APIs/Data Structures
Important C entry points/helpers: `sys_ptrace`, `get_set_sud`. Includes: `kselftest_harness.h`, `stdio.h`, `string.h`, `errno.h`, `sys/wait.h`, `sys/syscall.h`, `sys/prctl.h`, `linux/ptrace.h`. Defines/constants: `_GNU_SOURCE`. Kernel/libc calls visible in source: `fork`, `waitpid`.

## Control Flow
Control flow is organized by kselftest harness fixtures/tests: setup prepares kernel objects or process state, each TEST/TEST_F exercises one ABI path, and harness teardown or process exit reports the result.

## Dependencies
kselftest harness, Linux prctl API, ptrace API and tracee stop semantics.

## Integration Points
Integrated into the ptrace selftest suite and exercises tracer/tracee behavior visible through kernel ptrace requests.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Build signal is successful compilation against `kselftest_harness.h`; runtime signal is harness PASS/FAIL/SKIP output and process exit status.
