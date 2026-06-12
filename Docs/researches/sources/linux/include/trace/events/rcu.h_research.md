# Research: sources/linux/include/trace/events/rcu.h

## Purpose
Defines the `rcu` trace system for RCU utilization, grace periods, expedited paths, nocb wakeups, preempted tasks, quiescent-state reporting, stalls, callbacks, batches, torture reads, and barriers.

## Important APIs/Data Structures
Tracepoints include `rcu_utilization`, many `TRACE_EVENT_RCU` events such as `rcu_grace_period`, `rcu_future_grace_period`, `rcu_grace_period_init`, `rcu_exp_grace_period`, `rcu_exp_funnel_lock`, optional `rcu_nocb_wake`, `rcu_preempt_task`, `rcu_unlock_preempted_task`, `rcu_quiescent_state_report`, `rcu_fqs`, `rcu_watching`, `rcu_callback`, `rcu_segcb_stats`, `rcu_batch_start`, callback invocation/free events, `rcu_sr_normal`, `rcu_batch_end`, `rcu_torture_read`, and `rcu_barrier`.

## Control Flow
RCU core emits events through grace-period state machines, callback queueing/invocation, expedited funnel locking, stall detection, and test paths. `TRACE_EVENT_RCU` resolves to real events when `CONFIG_RCU_TRACE` is enabled and to notrace events otherwise.

## Dependencies
Includes `linux/tracepoint.h`; major sections are guarded by `CONFIG_RCU_TRACE`, `CONFIG_TREE_RCU`, and `CONFIG_RCU_NOCB_CPU`.

## Integration Points
The header is the primary trace ABI for RCU internals. It supports diagnosing grace-period latency, callback backlog, offloaded callback wakeups, stalls, and torture-test behavior.

## Risks
RCU events are subtle and require state-machine context. Configuration controls event availability. Callback pointers and CPU masks expose kernel internals, and high callback rates can generate large traces.

## Test/Build Signals
Build validation should cover RCU trace and non-trace configs. Runtime signals are grace-period start/end, callback queue/invoke, and stall-warning events during RCU-heavy workloads or rcutorture.
