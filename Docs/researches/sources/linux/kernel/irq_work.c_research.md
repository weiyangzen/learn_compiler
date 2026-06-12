# Research: sources/linux/kernel/irq_work.c

## Purpose
`irq_work.c` provides an NMI-safe framework for queuing callbacks that run from hard IRQ context or, for lazy/PREEMPT_RT work, from a per-CPU IRQ work thread. It is used when code must schedule a small callback on a CPU without relying on normal workqueues.

## Important APIs/Data Structures
- Per-CPU queues: `raised_list` for immediate hard IRQ work and `lazy_list` for lazy or RT-threaded work.
- Per-CPU `irq_workd` stores the PREEMPT_RT smpboot thread, and `irq_work_wakeup` is a hard IRQ work item used to wake a remote CPU's thread.
- Public APIs: `irq_work_queue()`, `irq_work_queue_on()`, `irq_work_needs_cpu()`, `irq_work_single()`, `irq_work_run()`, `irq_work_tick()`, and `irq_work_sync()`.
- State bits in `work->node.a_flags` include claimed, pending, busy, lazy, hard IRQ, and call-single type flags.
- Architecture hook `arch_irq_work_raise()` sends or simulates a local IRQ-work interrupt.

## Control Flow
Queueing first atomically claims a work item; if it is already pending, no new interrupt is raised. Local queueing disables preemption, chooses the lazy or raised list based on work flags and PREEMPT_RT policy, adds the work to an llist, and raises an IRQ-work interrupt unless the work is lazy and a tick is expected. Remote queueing claims the work and either uses the SMP call-single queue directly or, on PREEMPT_RT for non-hard work, enqueues the item on the remote lazy list and sends a hard wakeup work item. Running drains an llist, clears pending, executes callbacks under lockdep IRQ-work state, clears busy if no one requeued, and wakes synchronizers when needed. Ticks run raised work on architectures without IRQ-work interrupts and process or wake lazy work.

## Dependencies
The file depends on lockless linked lists, atomic flags, preemption control, SMP call-single infrastructure, nohz tick state, smpboot threads, RCU wait primitives, lockdep, KASAN auxiliary stack recording, and IPI tracepoints.

## Integration Points
Architectures provide `arch_irq_work_raise()` and `arch_irq_work_has_interrupt()` behavior. Hotplug calls flush SMP call-function queues that run IRQ work. PREEMPT_RT uses per-CPU `irq_work/%u` threads for non-hard IRQ work. Callers use `irq_work_sync()` to wait until a queued callback is no longer busy.

## Risks
The atomic flag protocol is the core safety mechanism; incorrect flag transitions can lose callbacks or allow reuse while busy. Remote queueing is not NMI-safe when it must use architecture SMP IPI backends, and the code warns on remote queueing from NMI. Lazy work may wait for a tick unless nohz stopped ticks force an interrupt. `irq_work_sync()` may spin for hard IRQ work on architectures with real IRQ-work interrupts, so callers must not hold resources needed by the callback.

## Test/Build Signals
Build coverage varies with `CONFIG_SMP` and `CONFIG_PREEMPT_RT`. Runtime signals include callbacks executing on the requested CPU, no lost requeues while busy, successful CPU hotplug flushing, PREEMPT_RT `irq_work/%u` threads waking for lazy work, no remote-from-NMI warnings, and `irq_work_sync()` returning after callback completion.
