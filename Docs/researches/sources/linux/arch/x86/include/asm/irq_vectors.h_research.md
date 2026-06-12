# Research: sources/linux/arch/x86/include/asm/irq_vectors.h

## Purpose
Defines the architectural vector-number layout for x86 exceptions, external interrupts, IPIs, posted interrupts, Hyper-V callbacks, and other special vectors.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_IRQ_VECTORS_H`, `NMI_VECTOR`, `FIRST_EXTERNAL_VECTOR`, `IA32_SYSCALL_VECTOR`, `ISA_IRQ_VECTOR`, `SPURIOUS_APIC_VECTOR`, `ERROR_APIC_VECTOR`, `RESCHEDULE_VECTOR`, `CALL_FUNCTION_VECTOR`, `CALL_FUNCTION_SINGLE_VECTOR`, `THERMAL_APIC_VECTOR`, `THRESHOLD_APIC_VECTOR` (plus 26 more in the file)

## Control Flow
No runtime logic locally; consumers allocate or compare against these constants when installing handlers or routing vectors.

## Dependencies
- Direct includes: `<linux/threads.h>`.
- Build signal from the file itself: approximately 148 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Shared by APIC, entry code, IRQ routing, perf, KVM, Hyper-V, and any logic that needs a stable symbolic vector number.

## Risks
Vector numbering is a global architectural namespace. Collisions or bad reservations can break interrupt routing system-wide.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
