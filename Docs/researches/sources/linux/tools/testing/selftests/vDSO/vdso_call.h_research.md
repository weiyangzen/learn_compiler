# Research: sources/linux/tools/testing/selftests/vDSO/vdso_call.h

## Purpose
Provides a portable macro for invoking vDSO function pointers, with a special PowerPC inline-assembly path to handle register/condition behavior.

## Important APIs/Data Structures
Defines `LOADARGS_1`, `LOADARGS_2`, `LOADARGS_3`, `LOADARGS_5`, and `VDSO_CALL`; non-PowerPC expands to a direct function call.

## Control Flow
On PowerPC, arguments and function pointer are loaded into fixed registers, `bctrl` calls through CTR, and negative errno return conversion is handled. Other architectures call `fn(args)` directly.

## Dependencies
Depends on Linux auxv `AT_SYSINFO_EHDR`, ELF/vDSO ABI details, architecture-specific symbol names from `vdso_config.h`, `parse_vdso` where symbol lookup is needed, kselftest helpers, and normal libc/syscall facilities unless built freestanding.

## Integration Points
Part of the vDSO selftests suite. These files combine architecture configuration, vDSO ELF parsing, direct function invocation, syscall comparisons, and kselftest output to validate userspace-visible vDSO behavior.

## Risks
Symbol availability varies by architecture and kernel config, so skips are expected. Time-order comparisons can be sensitive to clock behavior and scheduling. Parser state is global and initialization is not thread-safe by design. Assembly includes are brittle against source tree layout changes.

## Test/Build Signals
Builds through the vDSO Makefile. Runtime signals are kselftest pass/fail/skip messages, with skips when the vDSO mapping or specific symbol is missing.
