# Research: sources/linux/include/linux/irq_work.h

## Purpose
This header declares irq_work, a lightweight deferred callback mechanism that can be queued from IRQ/NMI-sensitive contexts and run via per-CPU interrupt work processing.

## Important APIs and Data Structures
The header initializes `struct irq_work` from `irq_work_types.h` with `IRQ_WORK_INIT()`, `IRQ_WORK_INIT_LAZY()`, `IRQ_WORK_INIT_HARD()`, `DEFINE_IRQ_WORK()`, and `init_irq_work()`. It exposes state checks `irq_work_is_pending()`, `irq_work_is_busy()`, and `irq_work_is_hard()`, plus `irq_work_queue()`, `irq_work_queue_on()`, `irq_work_tick()`, `irq_work_sync()`, `irq_work_run()`, `irq_work_needs_cpu()`, `irq_work_single()`, and `arch_irq_work_raise()`.

## Control Flow
Callers initialize a work item with a callback, queue it locally or on a target CPU, and optionally wait for completion with `irq_work_sync()`. Internal state moves through free, claimed, pending, and busy phases as documented in the header comment.

## Dependencies
It depends on `irq_work_types.h`, `rcuwait`, SMP call-single node types, atomic flags, and architecture support through `asm/irq_work.h` when `CONFIG_IRQ_WORK` is enabled.

## Integration Points
IRQ work is used by tracing, scheduler, perf, IRQ redirection, and other subsystems needing safe deferred callbacks from restricted contexts.

## Risks
The state machine is compact and atomic; reinitializing queued work or freeing before sync can race with callbacks. Hard IRQ work differs from lazy work and affects lockdep context.

## Test/Build Signals
Builds should cover `CONFIG_IRQ_WORK` enabled and disabled. Runtime tests should check local and remote queueing, sync behavior, repeated queue attempts, lazy tick processing, and hard-IRQ work classification.
