# Research: sources/linux/tools/testing/selftests/vDSO/vdso_test_correctness.c

## Purpose
Performs broader correctness checks for vDSO time/getcpu symbols against syscalls and vsyscall getcpu where present.

## Important APIs/Data Structures
Uses global vDSO function pointers, syscall wrappers, comparison helpers `ts_leq`, `ts64_leq`, `tv_leq`, symbol-fill logic, and per-clock test functions.

## Control Flow
Main resolves symbols, tests clock_gettime and clock_gettime64 across valid and invalid clock ids, checks gettimeofday ordering/timezone, checks time return consistency, then tests getcpu while iterating sched_setaffinity CPUs.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
