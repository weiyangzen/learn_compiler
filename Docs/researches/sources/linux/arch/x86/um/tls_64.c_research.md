# Research: sources/linux/arch/x86/um/tls_64.c

## Purpose
- Implements x86 runtime, tooling, or UML behavior scoped to `sources/linux/arch/x86/um/tls_64.c`.

## Important APIs/Data Structures
- Key local symbols: clear_flushed_tls, arch_set_tls
- Exposed or relied-on interfaces are informed by includes such as: linux/sched.h, asm/ptrace-abi.h

## Control Flow
- Primary callable units include: clear_flushed_tls, arch_set_tls
- Functions generally validate inputs or machine state and then return translated status/results.

## Dependencies
- Direct includes: linux/sched.h, asm/ptrace-abi.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Notable local entry points or exported helpers include: clear_flushed_tls, arch_set_tls

## Risks
- ABI-facing logic here is sensitive to 32/64-bit layout assumptions and host/kernel register or TLS semantics.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
