# Research: sources/linux/tools/testing/selftests/vDSO/vdso_config.h

## Purpose
Centralizes architecture-specific vDSO version strings, exported symbol naming conventions, and 32-bit markers used by all vDSO tests.

## Important APIs/Data Structures
Defines `VDSO_VERSION`, `VDSO_NAMES`, optional `VDSO_32BIT`, and static arrays `versions[7]` and `names[2][8]` for gettimeofday, clock_gettime, time, clock_getres, getcpu, clock_gettime64, getrandom, and clock_getres_time64.

## Control Flow
Preprocessor architecture branches select indexes into the arrays. Runtime tests then use those indexes to query symbols through `vdso_sym`.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
