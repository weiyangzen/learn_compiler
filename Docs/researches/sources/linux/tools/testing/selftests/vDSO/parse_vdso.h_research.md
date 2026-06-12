# Research: sources/linux/tools/testing/selftests/vDSO/parse_vdso.h

## Purpose
Declares the vDSO parser API and documents the intended initialization and lookup sequence for test programs.

## Important APIs/Data Structures
Exports `vdso_init_from_sysinfo_ehdr(uintptr_t base)` and `vdso_sym(const char *version, const char *name)`.

## Control Flow
Callers obtain `AT_SYSINFO_EHDR`, initialize parser state once, then resolve and cache vDSO symbols. The header itself has no runtime logic.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
