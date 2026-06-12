# Research: sources/linux/tools/testing/selftests/vDSO/vdso_test_getcpu.c

## Purpose
Smoke-tests the configured vDSO getcpu symbol by resolving it and printing the current CPU/node.

## Important APIs/Data Structures
Uses `getauxval`, `vdso_init_from_sysinfo_ehdr`, `vdso_sym`, typedef `getcpu_t`, and `VDSO_CALL`.

## Control Flow
Main skips without vDSO mapping or symbol, calls getcpu with CPU/node outputs, and returns pass/fail based on the vDSO return code.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
