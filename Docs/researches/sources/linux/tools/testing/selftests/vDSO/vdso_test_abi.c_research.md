# Research: sources/linux/tools/testing/selftests/vDSO/vdso_test_abi.c

## Purpose
Runs a planned ABI conformance suite over common vDSO time symbols and clock ids, comparing clock_getres values with syscalls and reporting kselftest results.

## Important APIs/Data Structures
Defines function pointer typedefs for gettimeofday, clock_gettime, clock_gettime64, clock_getres, clock_getres_time64, and time; uses `VDSO_TEST_PLAN 38` and helper functions for each symbol/clock combination.

## Control Flow
Main checks `AT_SYSINFO_EHDR`, initializes parser state, sets the plan, then tests gettimeofday, nine clock ids for gettime/getres pairs, optional time64 variants, and time.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
