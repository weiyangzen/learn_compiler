# Research: sources/linux/arch/x86/include/asm/irq_work.h

## Purpose
Provides the x86 predicate that reports whether IRQ-work can raise a self-interrupt, based on local APIC availability.

## Important APIs/Data Structures
- Exported or inline routines: `boot_cpu_has`
- Important macros/constants: `_ASM_IRQ_WORK_H`

## Control Flow
The inline helper returns true only when local APIC support is built and the boot CPU advertises APIC.

## Dependencies
- Direct includes: `<asm/cpufeature.h>`.
- Build signal from the file itself: approximately 19 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by the generic IRQ-work subsystem to decide which wakeup mechanism is available on x86.

## Risks
Small surface, but a wrong answer changes latency and wakeup behavior for deferred work.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
