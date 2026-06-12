# Research: sources/linux/arch/x86/um/Kconfig

## Purpose
- Declares x86 UML configuration switches and selects architecture capabilities used by the listed UML sources.

## Important APIs/Data Structures
- Key local symbols: UML_X86, 64BIT, X86_32, X86_64, ARCH_HAS_SC_SIGNALS, GENERIC_HWEIGHT

## Control Flow
- Configuration flow is menu-driven and evaluates defaults/selects for 6 config symbols in this file.
- Additional config content is pulled in via: arch/x86/Kconfig.cpu

## Dependencies
- Depends on sourced Kconfig fragments: arch/x86/Kconfig.cpu

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Notable local entry points or exported helpers include: UML_X86, 64BIT, X86_32, X86_64, ARCH_HAS_SC_SIGNALS, GENERIC_HWEIGHT

## Risks
- Main risk is architectural fragility rather than complex local logic.

## Test/Build Signals
- Build enablement depends on selected config symbols and architecture defaults declared here.
