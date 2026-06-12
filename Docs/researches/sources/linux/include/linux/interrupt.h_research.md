# Research: sources/linux/include/linux/interrupt.h

## Purpose
This header defines the kernel-facing interrupt, softirq, and tasklet interfaces. It is a central contract for registering IRQ/NMI handlers, controlling interrupt enablement and wake behavior, describing interrupt affinity, raising softirqs, and using legacy tasklet bottom halves.

## Important APIs/Data Structures
Key flags include `IRQF_TRIGGER_*`, `IRQF_SHARED`, `IRQF_ONESHOT`, `IRQF_NO_SUSPEND`, `IRQF_NO_AUTOEN`, and `IRQF_TIMER`. `irq_handler_t` is the handler signature, and `struct irqaction` records a registered handler, threaded handler, flags, device cookie, affinity, and proc entry. Affinity state is represented by `struct irq_affinity`, `struct irq_affinity_desc`, and `struct irq_affinity_notify`. Softirq APIs include `open_softirq()`, `raise_softirq()`, and `__raise_softirq_irqoff()`. `struct tasklet_struct` plus `DECLARE_TASKLET*`, `tasklet_schedule()`, `tasklet_disable()`, `tasklet_enable()`, and `tasklet_kill()` form the deprecated tasklet API.

## Control Flow
IRQ users call `request_irq()` or `request_threaded_irq()` to bind a primary and optional threaded handler to an IRQ, and release it with `free_irq()`. Managed variants tie this lifecycle to a `struct device`. Disable/enable helpers gate delivery, while wake helpers delegate to `irq_set_irq_wake()`. Softirq users register an action with `open_softirq()` and later raise it. Tasklet scheduling sets `TASKLET_STATE_SCHED` atomically, then calls the low-level scheduler only when transitioning from unscheduled to scheduled.

## Dependencies
The header depends on IRQ return types, hardirq state, IRQ flags, hrtimers, krefs, cpumasks, workqueues, jump labels, atomics, and architecture IRQ/ptrace/section definitions. Several paths compile differently under `CONFIG_SMP`, `CONFIG_PREEMPT_RT`, `CONFIG_IRQ_FORCED_THREADING`, `CONFIG_GENERIC_IRQ_PROBE`, and `CONFIG_PROC_FS`.

## Integration Points
Device drivers use this header for interrupt registration. Power management uses suspend/resume and wake controls. `/proc/irq` and interrupt display code use `init_irq_proc()`, `show_interrupts()`, and `arch_show_interrupts()`. Scheduler and timer code interact through softirq IDs, `ksoftirqd`, and `ktimerd`.

## Risks
Handler flags must match hardware triggering and sharing requirements. Incorrect threaded IRQ use can leave lines disabled or re-enable too early. Affinity APIs are limited or stubbed on non-SMP builds. Tasklets are explicitly deprecated and have subtle self-serialization and disable/wait semantics. Softirq additions are discouraged because they affect global interrupt latency.

## Test/Build Signals
Compile coverage depends heavily on configuration: SMP vs UP, RT vs non-RT, procfs, and generic IRQ probing. Useful signals include successful driver builds using `request_irq()`, lockdep builds for lockdep-specific disable helpers, and runtime interrupt accounting through `/proc/interrupts`.
