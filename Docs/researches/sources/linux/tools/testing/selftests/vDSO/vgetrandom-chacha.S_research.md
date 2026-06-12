# Research: sources/linux/tools/testing/selftests/vDSO/vgetrandom-chacha.S

## Purpose
Acts as an architecture dispatch wrapper that includes the correct vDSO Chacha20 assembly implementation for the current architecture.

## Important APIs/Data Structures
Defines `__ASSEMBLY__` and conditionally includes architecture-specific `vgetrandom-chacha.S` files for arm64, loongarch, powerpc, riscv64, s390x, and x86_64.

## Control Flow
The assembler preprocesses this file and pulls in exactly one arch implementation when the target macro matches. There is no standalone algorithm in this wrapper.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
