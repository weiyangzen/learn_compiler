# Research: sources/linux/arch/x86/um/bugs_32.c

## Purpose
- Implements x86 runtime, tooling, or UML behavior scoped to `sources/linux/arch/x86/um/bugs_32.c`.

## Important APIs/Data Structures
- Key local symbols: cmov_sigill_test_handler, arch_check_bugs, arch_examine_signal
- Exposed or relied-on interfaces are informed by includes such as: arch.h, signal.h, kern_util.h, longjmp.h, sysdep/ptrace.h, generated/asm-offsets.h

## Control Flow
- Primary callable units include: cmov_sigill_test_handler, arch_check_bugs, arch_examine_signal

## Dependencies
- Direct includes: arch.h, signal.h, kern_util.h, longjmp.h, sysdep/ptrace.h, generated/asm-offsets.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Notable local entry points or exported helpers include: cmov_sigill_test_handler, arch_check_bugs, arch_examine_signal

## Risks
- Behavior depends on architecture-specific invariants that are not strongly guarded by generic kernel abstractions.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
