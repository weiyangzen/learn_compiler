# Research: sources/linux/tools/testing/selftests/timers/nanosleep.c

## Purpose
Validates `clock_nanosleep` behavior across many clock ids, including absolute sleeps and remaining-time reporting after interruption.

## Important APIs/Data Structures
Uses `clockstring`, `in_order`, `timespec_add`, `nanosleep_test`, `dummy_event_handler`, `nanosleep_test_remaining`, and constants for unsupported clock ids.

## Control Flow
Main iterates clocks, skips unsupported ones, runs short sleep tests and a signal-interrupted remaining-time test, and records kselftest results per clock.

## Dependencies
Depends on POSIX clocks, signals, realtime library, and `include/vdso/time64.h` constants.

## Integration Points
Core timer suite program and a child dependency of `change_skew`.

## Risks
Latency and signal delivery races can make timing assertions sensitive. Some clocks are intentionally unsupported and skipped.

## Test/Build Signals
Build via timers Makefile. Runtime signal is kselftest plan result across supported clocks.
