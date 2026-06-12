# Research: sources/linux/tools/testing/selftests/vDSO/vdso_test_getrandom.c

## Purpose
Tests and optionally benchmarks the vDSO getrandom implementation, including opaque state allocation, normal random fills, time namespace behavior, and syscall-avoidance under ptrace.

## Important APIs/Data Structures
Defines global `vgrnd` state with mutex, `vgetrandom_get_state`, `vgetrandom_init`, wrapper `vgetrandom`, benchmark worker functions, `kselftest`, and CLI modes `bench-single`, `bench-multi`, and `fill`.

## Control Flow
Default mode initializes vDSO getrandom, performs repeated random fills, forks a traced child in a time namespace, and fails if the traced call falls back to syscall getrandom with the test buffer. Bench modes compare vDSO, libc, and syscall loops.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
