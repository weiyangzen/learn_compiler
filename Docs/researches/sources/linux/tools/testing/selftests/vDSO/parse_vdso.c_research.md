# Research: sources/linux/tools/testing/selftests/vDSO/parse_vdso.c

## Purpose
Implements a small ELF dynamic-symbol parser for the vDSO mapping so tests can resolve versioned vDSO functions without relying on libc dynamic loading.

## Important APIs/Data Structures
Defines static `vdso_info`, SysV and GNU hash helpers, `vdso_init_from_sysinfo_ehdr`, `vdso_match_version`, `check_sym`, and exported `vdso_sym`.

## Control Flow
Initialization validates ELF class, reads program headers, locates PT_LOAD/PT_DYNAMIC, extracts string/symbol/hash/version tables, and marks state valid. Lookup hashes the requested name, walks GNU or SysV hash chains, checks symbol type/bind/name/version, and returns the relocated function address.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
