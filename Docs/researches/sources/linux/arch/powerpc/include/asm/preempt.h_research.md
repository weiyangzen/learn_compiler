# Research: sources/linux/arch/powerpc/include/asm/preempt.h

## Purpose
Adds the PowerPC-specific `need_irq_preemption()` policy on top of the generic Linux preemption interface.

## Important APIs/data structures
The header includes `asm-generic/preempt.h`, declares the dynamic-preemption static key `sk_dynamic_irqentry_exit_cond_resched` when `CONFIG_PREEMPT_DYNAMIC` is enabled, and defines `need_irq_preemption()` either as a static-branch test or as a compile-time `CONFIG_PREEMPTION` check.

## Control flow
IRQ-exit code calls `need_irq_preemption()` to decide whether it should consider rescheduling before returning. Under dynamic preemption the branch can be toggled at runtime with jump labels; otherwise the decision degenerates into a fixed configuration constant.

## Dependencies
The file depends on the generic preemption header and, for dynamic mode, on Linux jump-label infrastructure. It has no PowerPC-only data structures beyond selecting the architecture’s IRQ-exit policy hook.

## Integration points
This header feeds into low-level interrupt return logic and any architecture code that needs to know whether IRQ context should trigger preemption checks. It is one of the places where generic PREEMPT and PREEMPT_DYNAMIC semantics get specialized for PowerPC entry/exit code.

## Risks
Because the file is tiny, most risk is semantic rather than structural: the wrong condition here changes rescheduling behavior for every interrupt return path. Dynamic static-key state must also stay aligned with the kernel’s selected preemption mode.

## Test/build signals
Build confidence comes from compiling kernels with and without `CONFIG_PREEMPT_DYNAMIC`. Runtime confidence requires expected rescheduling behavior on IRQ exit in both static and dynamically switched preemption modes.
