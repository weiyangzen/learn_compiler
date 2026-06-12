# Research: sources/linux/kernel/sched/stats.h

## Purpose
`stats.h` is the scheduler's inline accounting interface for schedstats, PSI, and sched_info. It gives scheduler code a common set of helpers that either update real accounting state when the relevant config is enabled or compile into low-cost no-ops when disabled.

## Important APIs/Data Structures
Under `CONFIG_SCHEDSTATS`, it declares the static key `sched_schedstats`, runqueue accounting helpers `rq_sched_info_arrive()`, `rq_sched_info_depart()`, and `rq_sched_info_dequeue()`, schedstat macros such as `schedstat_enabled()`, `schedstat_inc()`, `schedstat_add()`, `schedstat_set()`, `schedstat_val()`, and declarations for the three non-inline update helpers implemented in `stats.c`. `check_schedstat_required()` warns when scheduler stat tracepoints are active but schedstats are disabled.

For fair group scheduling, `struct sched_entity_stats` pairs a `struct sched_entity` with `struct sched_statistics`, and `__schedstats_from_se()` maps either a group entity or task entity to its statistics storage. Under `CONFIG_PSI`, the header declares `psi_task_change()`, `psi_task_switch()`, optional IRQ-time PSI accounting, and inline enqueue/dequeue/switch helpers. Under `CONFIG_SCHED_INFO`, it defines `sched_info_enqueue()`, `sched_info_dequeue()`, `sched_info_arrive()`, `sched_info_depart()`, and `sched_info_switch()`.

## Control Flow
Schedstat macros check the `sched_schedstats` static key for externally visible updates, while double-underscore macros perform unconditional field mutation for call sites already gated or internal helpers. The wait/sleep/block helpers are declared here and implemented in `stats.c`.

PSI enqueue/dequeue flow distinguishes wakeups, same-runqueue restore/save operations, runnable migrations, sleeping migrations, delayed dequeue state, and task-switch-mediated sleeps. `psi_enqueue()` sets or clears PSI task flags based on enqueue flags and task state. `psi_dequeue()` ignores save operations and switch-imminent sleeps, otherwise clears PSI state. `psi_ttwu_dequeue()` handles wakeup migration from the old runqueue under task rq locking, and `psi_sched_switch()` delegates switch accounting.

Sched_info flow tracks the first time a task is queued, accounts wait time on dequeue or arrival, updates min/max run delay and timestamps, accounts runqueue aggregate delay, and records runtime on departure. `sched_info_switch()` applies departure and arrival accounting around context switches while skipping idle-task statistics.

## Dependencies
The header expects scheduler internals from `sched.h`, including `struct rq`, `struct task_struct`, `struct sched_entity`, `struct sched_statistics`, runqueue clocks, task state predicates, enqueue/dequeue flags, `task_rq()`, task rq locking, and tracepoint-enabled predicates. It also depends on PSI flags and static key state when `CONFIG_PSI` is enabled, and on sched_info fields in `task_struct` when `CONFIG_SCHED_INFO` is enabled.

## Integration Points
This file is included from `sched.h`, making its helpers available throughout scheduler implementation code. It integrates task/runqueue accounting with `/proc/schedstat`, scheduler tracepoints, PSI pressure accounting, delay accounting, and context-switch paths. Its disabled-config stubs let common scheduler code remain readable without scattering accounting-specific preprocessor checks.

## Risks
The helpers rely on caller-held runqueue locks for atomic updates where noted. PSI state is subtle because sleeping state persists across migrations while runnable state is tied to runqueues; incorrect enqueue/dequeue flags can double-count or drop pressure states. Sched_info uses runqueue clocks from potentially different CPUs, so dequeue-side correction is needed to reduce clock-skew effects. Disabled stubs must preserve type compatibility and avoid evaluating state in ways that change behavior.

## Test/Build Signals
Build coverage should include `CONFIG_SCHEDSTATS`, `CONFIG_PSI`, `CONFIG_IRQ_TIME_ACCOUNTING`, `CONFIG_SCHED_INFO`, and `CONFIG_FAIR_GROUP_SCHED` both enabled and disabled. Runtime signals include plausible `/proc/schedstat` delay counters, PSI pressure changes during CPU, memory, and I/O stalls, correct sched_info fields under `/proc` or tracing consumers, and no one-time warning from `check_schedstat_required()` unless tracepoints are intentionally active without schedstats.
