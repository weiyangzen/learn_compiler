# Research: sources/linux/arch/x86/um/sysrq_32.c

## Purpose
- Implements x86 runtime, tooling, or UML behavior scoped to `sources/linux/arch/x86/um/sysrq_32.c`.

## Important APIs/Data Structures
- Key local symbols: show_regs
- Exposed or relied-on interfaces are informed by includes such as: linux/kernel.h, linux/smp.h, linux/sched.h, linux/sched/debug.h, linux/kallsyms.h, asm/ptrace.h

## Control Flow
- Primary callable units include: show_regs

## Dependencies
- Direct includes: linux/kernel.h, linux/smp.h, linux/sched.h, linux/sched/debug.h, linux/kallsyms.h, asm/ptrace.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Notable local entry points or exported helpers include: show_regs

## Risks
- Behavior depends on architecture-specific invariants that are not strongly guarded by generic kernel abstractions.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
