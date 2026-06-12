# Research: sources/linux/tools/testing/selftests/timens/futex.c

## Purpose
Tests futex absolute timeout behavior against time namespace shifted clocks.

## Important APIs/Data Structures
Defines `run_test` using `syscall(SYS_futex, ..., FUTEX_WAIT_BITSET, ...)`, `CLOCK_REALTIME`, `CLOCK_MONOTONIC`, and `CLOCK_BOOTTIME` variants.

## Control Flow
Main creates a time namespace, sets clock offsets, enters the namespace, then runs futex wait tests for supported clocks. Each test prepares an absolute timeout in the shifted clock and expects the futex wait to time out after the intended interval.

## Dependencies
Depends on `timens.h`, `log.h`, futex syscall ABI, namespace permissions, and supported timer configuration.

## Integration Points
Part of the timens kselftest target set, covering futex timeout conversion across namespace offsets.

## Risks
Futex ABI differences and unsupported clock ids can affect coverage. Like other timing tests, scheduler delays may influence tolerance checks.

## Test/Build Signals
Build through timens Makefile. Runtime pass/fail is emitted via kselftest helpers.
