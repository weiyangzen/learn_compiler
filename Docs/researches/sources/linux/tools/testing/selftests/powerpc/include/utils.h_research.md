# Research: sources/linux/tools/testing/selftests/powerpc/include/utils.h

## Purpose
Defines common PowerPC selftest helpers for capability checks, process/thread control, failure/skip macros, perf-event wrappers, signal helpers, CPU binding, and low-level register-access declarations.

## Important APIs/Data Structures
Important macros include `FAIL_IF`, `FAIL_IF_MSG`, `FAIL_IF_EXIT`, `SKIP_IF`, `MAGIC_SKIP_RETURN_VALUE`, `BIND_CPU_ANY`, and `__cacheline_aligned`. Function declarations cover HWCAP/HWCAP2 probing, `run_test()`, `test_harness()`, `pick_online_cpu()`, `bind_to_cpu()`, `perf_event_open()`, `sigaction` setup, timing, child process helpers, and endian/register utilities through `reg.h`.

## Control Flow
Tests use the macros to short-circuit on failed expectations or unsupported features, usually returning the harness skip value. Capability helpers query aux vectors, and perf/syscall helpers centralize platform-specific setup before test-specific loops execute.

## Dependencies
Includes libc headers, Linux `auxvec` and `perf_event` definitions, PowerPC `asm/cputable.h`, `reg.h`, `unistd.h`, and syscall declarations. Some behavior depends on PowerPC HWCAP bits and kernel perf support.

## Integration Points
This is the common dependency for most listed math, mm, mce, PAPR, and PMU tests. It integrates individual test bodies with `../harness.c` and converts local assertions into selftest-compatible return values.

## Risks
Macros return from the current function, so misuse inside cleanup-sensitive code can leak mappings, fds, or child processes. Capability checks must match the instructions used by a test or unsupported machines may crash instead of skip.

## Test/Build Signals
Compile signals include no missing prototypes when tests include `utils.h` with `../utils.c` and `../harness.c`. Runtime signals are consistent skip return `99`, clear failure messages, and successful CPU/perf setup on supported systems.
