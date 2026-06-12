# Research: sources/linux/tools/testing/selftests/ptrace/vmaccess.c

## Purpose
Ptrace access-mode test checking `/proc/self/mem` and `/proc/<pid>/mem` behavior around attach state and thread-shared mappings.

## Important APIs/Data Structures
Important C entry points/helpers: `vmaccess`, `attach`. Includes: `kselftest_harness.h`, `stdio.h`, `fcntl.h`, `pthread.h`, `signal.h`, `unistd.h`, `sys/ptrace.h`. Defines/constants: none visible in this file. Kernel/libc calls visible in source: `open`, `fork`, `ptrace`, `waitpid`.

## Control Flow
Control flow is organized by kselftest harness fixtures/tests: setup prepares kernel objects or process state, each TEST/TEST_F exercises one ABI path, and harness teardown or process exit reports the result.

## Dependencies
kselftest harness, ptrace API and tracee stop semantics, procfs runtime files, pthread support.

## Integration Points
Integrated into the ptrace selftest suite and exercises tracer/tracee behavior visible through kernel ptrace requests.

## Risks
timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation against `kselftest_harness.h`; runtime signal is harness PASS/FAIL/SKIP output and process exit status.
