# Research: sources/linux/tools/testing/selftests/vDSO/vdso_test_chacha.c

## Purpose
Verifies architecture-provided vDSO Chacha20 block generation against a C reference implementation over randomized trials, split boundaries, and counter wrap cases.

## Important APIs/Data Structures
Defines `cpu_has_capabilities`, `rol32`, `reference_chacha20_blocks`, weak `__arch_chacha20_blocks_nostack`, and constants for trials/block sizes.

## Control Flow
Main checks CPU capabilities, generates random keys, computes reference blocks, calls the arch implementation in every split position, compares output/counters, then tests near-counter-limit behavior.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
