# Research: sources/linux/arch/powerpc/include/asm/irq.h

## Purpose
Defines high-level IRQ topology constants, per-CPU interrupt-stack declarations, and a few architecture IRQ hooks. It is the lighter-weight companion to the lower-level masking logic in `hw_irq.h`.

## Important APIs/Data Structures
- `NR_IRQS` and `NR_IRQS_LEGACY` describe virtual IRQ capacity and legacy ISA reservation.
- `ppc_n_lost_interrupts` tracks lost interrupts.
- `virq_to_hw()` translates a Linux virq to hardware numbering.
- Per-CPU IRQ context stack pointers include `hardirq_ctx`, `softirq_ctx`, and BookE-specific `critirq_ctx`, `dbgirq_ctx`, and `mcheckirq_ctx`.
- Exported helpers include `__do_IRQ()`, `irq_choose_cpu()`, and optional `arch_trigger_cpumask_backtrace()`.

## Control Flow
- Interrupt entry code eventually dispatches into `__do_IRQ()`.
- SMP affinity selection can use `irq_choose_cpu()`.
- Some subarchitectures allocate dedicated interrupt-context stacks declared here.

## Dependencies
- Depends on Linux thread, list, radix-tree, atomic, and cpumask infrastructure.
- BookE adds extra critical/debug/mcheck stack requirements.

## Integration Points
- Used by generic IRQ handling, SMP affinity logic, and low-level exception entry code that switches to interrupt stacks.

## Risks
- Stack-pointer arrays must remain synchronized with CPU hotplug and interrupt-stack allocation logic.
- Lost-interrupt accounting is only useful if all relevant paths update it consistently.

## Test/Build Signals
- Compile-time coverage is broad across PowerPC IRQ builds.
- Runtime validation includes correct interrupt-stack switching, virq translation, and SMP IRQ affinity behavior.
