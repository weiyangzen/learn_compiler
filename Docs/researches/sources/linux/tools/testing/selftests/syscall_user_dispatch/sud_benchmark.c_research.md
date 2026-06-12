# Research: sources/linux/tools/testing/selftests/syscall_user_dispatch/sud_benchmark.c

## Purpose
`sud_benchmark.c` measures syscall user dispatch overhead. It calibrates repeated `sysinfo()` calls, enables syscall user dispatch, traps one invalid syscall through `SIGSYS`, then compares average syscall time before and after dispatch is active.

## Important APIs/Data Structures
The file defines fallback constants for `PR_SET_SYSCALL_USER_DISPATCH`, selector values, and a `MAGIC_SYSCALL_1` invalid syscall number. Globals include `selector`, `trapped_call_count`, `native_call_count`, and calibration `factor`. On x86_64, external `syscall_dispatcher_start()`/`end()` symbols define the dispatcher-allowed region.

## Control Flow
`calibrate_set()` repeatedly calls `one_sysinfo_step()` until enough work approximates the target benchmark duration. `perf_syscall()` averages calibrated `sysinfo()` batches. `main()` installs a `SIGSYS` handler, measures baseline syscall time, enables dispatch with `prctl()`, blocks dispatch, invokes the magic syscall, verifies it was trapped, unblocks dispatch, measures again, and prints overhead. The handler unblocks dispatch, logs the syscall number with `write()`, updates counters, optionally re-blocks, and on x86_64 executes inline assembly around a raw syscall landing pad.

## Dependencies
It depends on signals, `prctl`, `syscall`, `sysinfo`, monotonic clocks, architecture-specific syscall dispatch trampolines, and kernel support for syscall user dispatch.

## Integration Points
The Makefile builds it as `TEST_GEN_PROGS_EXTENDED`. It complements `sud_test.c` by providing a performance signal rather than strict kselftest assertions.

## Risks
The signal handler uses `snprintf()`, which the comment notes is not signal-safe. Architecture support is narrow for blocked-return testing. Benchmark calibration is workload and system-load sensitive, so output should be treated as approximate.

## Test/Build Signals
A successful run prints baseline average syscall time, trapped/native counts, second average time, and percentage overhead. Failure exits occur on `sigaction`, `prctl`, missing trapping, unexpected native interception, or blocked-return selector errors.
