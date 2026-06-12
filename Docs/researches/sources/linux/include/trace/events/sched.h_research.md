# Research: sources/linux/include/trace/events/sched.h

## Purpose
This header defines scheduler tracepoints for task lifecycle, wakeups, context switches, migration, schedstat accounting, priority inheritance, NUMA balancing, capacity/utilization probes, and deadline scheduler hooks. It is one of the main kernel observability interfaces for understanding scheduling decisions and task state transitions.

## Important APIs/data structures
Generated trace APIs include `trace_sched_kthread_stop`, `trace_sched_kthread_work_queue_work`, `trace_sched_waking`, `trace_sched_wakeup`, `trace_sched_wakeup_new`, `trace_sched_switch`, `trace_sched_migrate_task`, `trace_sched_process_*`, `trace_sched_stat_*`, `trace_sched_pi_setprio`, `trace_sched_move_numa`, `trace_sched_stick_numa`, `trace_sched_swap_numa`, `trace_sched_skip_*_numa`, and `trace_sched_wake_idle_without_ipi`.

Reusable event classes include `sched_wakeup_template`, `sched_process_template`, `sched_stat_template`, `sched_stat_runtime`, and `sched_numa_pair_template`. Payloads are centered on `struct task_struct`, PIDs, comm names, priorities, CPU IDs, state bits, wait/runtime delays, NUMA node IDs, page counts, and execution filenames. The `DECLARE_TRACE()` entries near the end expose lower-level probe hooks for PELT utilization, CPU capacity, energy computation, scheduler entry/exit, state setting, resched requests, and deadline server events.

## Control flow
Scheduler code emits these tracepoints at decision boundaries: before/after wakeups, during context switches, on migration, at fork/exec/exit/wait, while updating accounting, and during NUMA balancing. The tracepoint macros snapshot task fields into per-event entries immediately, avoiding later reads from mutable scheduler state.

## Dependencies
The header includes `<linux/kthread.h>`, `<linux/sched/numa_balancing.h>`, `<linux/tracepoint.h>`, and `<linux/binfmts.h>`. It depends on scheduler-visible task, mm, NUMA, and binfmt structures. The trace definitions are finalized by `<trace/define_trace.h>` outside the guard.

## Integration points
This is consumed by kernel scheduler code, ftrace, perf sched tooling, BPF programs, and debugging scripts. The event names and fields form a de facto ABI for scheduler latency analysis, wakeup-to-run correlation, task lifecycle tracking, NUMA placement diagnosis, and capacity-aware scheduling studies.

## Risks
Scheduler tracepoints are high-frequency and can perturb timings when enabled. Task state and priority fields must be sampled carefully because they can change rapidly. User-space tooling depends on stable event names and common fields such as `prev_pid`, `next_pid`, `prev_state`, `target_cpu`, and `comm`. Conditional schedstat events also depend on scheduler stats configuration.

## Test/build signals
Build signals include successful expansion of both normal and schedstat trace macros. Runtime signals include populated `sched:*` events in tracingfs, working `perf sched` collection, and plausible context-switch/wakeup sequences under load. NUMA events should only appear when NUMA balancing paths run.
