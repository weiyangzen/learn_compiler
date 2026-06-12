# Research: sources/linux/tools/testing/selftests/timens/clock_nanosleep.c

## Purpose
Tests `clock_nanosleep` behavior inside a time namespace for monotonic and boottime alarm clocks, both relative and absolute sleeps.

## Important APIs/Data Structures
Defines `thread_args`, `test_sig`, `call_nanosleep`, and `run_test`; uses pthreads, signals, `clock_gettime`, `clock_nanosleep`, `unshare_timens`, `_settime`, `setns`, and kselftest result helpers.

## Control Flow
Main creates a child time namespace, offsets monotonic and boottime, joins `time_for_children`, then runs four sleep tests. Each test starts a thread sleeping one hour, interrupts it with `SIGUSR1`, checks that it returned with a remaining time near one hour, and records pass/fail.

## Dependencies
Depends on `timens.h`, `log.h`, pthreads, alarm timer support, namespace permissions, and `CLOCK_BOOTTIME_ALARM` availability.

## Integration Points
Part of the timens Makefile `TEST_GEN_PROGS`; validates that sleep APIs account for namespace offsets consistently.

## Risks
Signal timing is inherently racy. Unsupported alarm timers are skipped through `check_skip`, but namespace setup failures are hard failures.

## Test/Build Signals
Build uses `-pthread -lrt -ldl`. Runtime emits a four-test kselftest plan and exits pass/fail.
