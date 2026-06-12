# Research: sources/linux/arch/x86/include/asm/irq.h

## Purpose
Declares the small x86 core IRQ-entry interface, including per-CPU IRQ stack initialization, IRQ fixup, posted-interrupt wakeup hooks, and the top-level dispatch entry points.

## Important APIs/Data Structures
- Exported or inline routines: `irq_init_percpu_irqstack`, `fixup_irqs`, `kvm_set_posted_intr_wakeup_handler`, `native_init_IRQ`, `__handle_irq`, `init_ISA_irqs`
- Key data structures: structs `irq_desc`.
- Important macros/constants: `_ASM_X86_IRQ_H`, `__irq_entry`, `arch_trigger_cpumask_backtrace`

## Control Flow
Boot initializes the local IRQ stack and ISA IRQs, low-level entry eventually reaches `__handle_irq()`, and platform/KVM code may install a posted-interrupt wakeup callback.

## Dependencies
- Direct includes: `<asm/apicdef.h>`, `<asm/irq_vectors.h>`.
- Build signal from the file itself: approximately 50 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by entry code, boot-time IRQ initialization, KVM posted-interrupt wakeup handling, and late IRQ fixup paths.

## Risks
These are the handoff points between raw vector entry and generic IRQ handling. Bugs cause lost interrupts or misordered boot-time IRQ setup.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
