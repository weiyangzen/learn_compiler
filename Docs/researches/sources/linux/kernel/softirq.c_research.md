# Research: sources/linux/kernel/softirq.c

## Purpose
`softirq.c` implements Linux softirq dispatch, bottom-half enable/disable accounting, tasklet scheduling, interrupt entry/exit softirq invocation, and per-CPU kernel threads (`ksoftirqd`, and optionally `ktimers`) for deferred interrupt work.

## Important APIs/data structures
- `softirq_vec[NR_SOFTIRQS]` maps softirq numbers to registered action callbacks via `open_softirq()`.
- `DEFINE_PER_CPU(struct task_struct *, ksoftirqd)` stores each CPU's softirq thread.
- `raise_softirq()`, `raise_softirq_irqoff()`, and `__raise_softirq_irqoff()` set pending bits and wake execution contexts.
- `__local_bh_disable_ip()` and `__local_bh_enable_ip()` maintain bottom-half state; the implementation differs for `CONFIG_PREEMPT_RT`.
- `struct tasklet_head`, per-CPU `tasklet_vec`, and `tasklet_hi_vec` back tasklet queues.
- `tasklet_setup()`, `tasklet_init()`, `tasklet_kill()`, and tasklet unlock helpers are exported tasklet APIs.

## Control flow
Softirq producers call `raise_softirq*()`, which sets a pending bit and may wake `ksoftirqd`. Interrupt exit calls `__irq_exit_rcu()`, which invokes softirqs inline or wakes the per-CPU thread depending on context and forced threading. `handle_softirqs()` snapshots pending bits, clears them, enables interrupts, executes each registered action, then loops only within time and restart limits before punting remaining work to `ksoftirqd`. Tasklets enqueue onto per-CPU lists and are drained by the `TASKLET_SOFTIRQ` or `HI_SOFTIRQ` handlers.

## Dependencies
This file depends on interrupt context tracking, preemption counters, lockdep, RCU, tracing, per-CPU data, kthreads, workqueues, hrtimers, tick/nohz code, and `linux/smpboot.h` for per-CPU thread registration.

## Integration points
Subsystems register softirq actions with `open_softirq()`. IRQ entry/exit code uses `irq_enter*()` and `irq_exit*()`. Workqueues are integrated through `workqueue_softirq_action()` and `workqueue_softirq_dead()`. CPU hotplug registers `ksoftirqd` through `smpboot_register_percpu_thread()` and migrates tasklets from dead CPUs with a cpuhp state.

## Risks
Softirq fairness is bounded by a two-millisecond window and `MAX_SOFTIRQ_RESTART`; workloads that continually re-raise softirqs are deferred to `ksoftirqd`. PREEMPT_RT changes bottom-half semantics to allow preemption, so locking and wakeup conditions differ substantially. The local source contains duplicated lines around `bool preempt_on`, duplicate `tasklet_unlock_callback()`, and other repeated statements, which are build and review signals because some duplicates are harmless while others can cause compilation errors.

## Test/build signals
Boot initializes tasklet queues in `softirq_init()` and spawns `ksoftirqd` via `early_initcall(spawn_ksoftirqd)`. Relevant configurations include `CONFIG_PREEMPT_RT`, `CONFIG_TRACE_IRQFLAGS`, `CONFIG_IRQ_FORCED_THREADING`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_NO_HZ_COMMON`. Runtime warnings flag preempt count leaks from handlers, invalid tasklet state, and unexpected softirq changes after SMP call-function flushing.
