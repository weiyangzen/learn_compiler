# Research: sources/linux/arch/powerpc/include/asm/hw_irq.h

## Purpose
Implements the core PowerPC interrupt-enable, interrupt-mask, and soft-mask primitives. This header is the architecture's low-level IRQ state machine, especially on PPC64 where PACA-based soft masking is used.

## Important APIs/Data Structures
- `PACA_IRQ_*` bits describe pending asynchronous interrupt causes and hard-mask state.
- `IRQS_ENABLED`, `IRQS_DISABLED`, and `IRQS_PMI_DISABLED` define the soft-mask state machine.
- Low-level hardware toggles include `__hard_irq_enable()`, `__hard_irq_disable()`, `__hard_EE_RI_disable()`, and `__hard_RI_enable()`.
- Soft-mask operations include `irq_soft_mask_return()`, `irq_soft_mask_set()`, `arch_local_irq_{save,restore,enable,disable}()`, and `arch_irqs_disabled()`.
- Helper logic includes PMI pending management, idle-entry preparation hooks, replay decisions, and `hard_irq_disable()`.

## Control Flow
- PPC64 tracks local interrupt state primarily in `paca->irq_soft_mask`, while `irq_happened` records pending asynchronous sources that arrived while masked.
- Entry/exit code manipulates soft-mask bits, then conditionally reconciles them with MSR `EE`/`RI`.
- PMI-specific save/restore helpers provide a stricter masking mode when PMU behavior requires it.
- Non-PPC64 builds use simpler direct MSR-based local IRQ operations.

## Dependencies
- Depends on `pt_regs`, processor register helpers, and PPC64 PACA layout.
- BookE, 8xx, Book3S, and PPC64 configurations each select different low-level instructions or semantics.

## Integration Points
- Included by `irqflags.h` and consumed by the entire interrupt/exception subsystem.
- Idle code, PMU code, NMI handling, and soft-mask replay logic all rely on the primitives defined here.

## Risks
- This is concurrency-critical code; even small ordering changes can deadlock CPUs or lose interrupts.
- PPC64 keeps hardware and software mask state intentionally out of sync in some windows, which raises maintenance risk.
- Debugging errors here is difficult because failures often manifest under interrupt, NMI, or idle transitions.

## Test/Build Signals
- Compile-time coverage spans many PPC subarchitectures through config-dependent branches.
- Runtime validation requires interrupt storm handling, PMU delivery, idle transitions, and replay of soft-masked interrupts.
