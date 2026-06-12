# Research: sources/linux/include/linux/rcutiny.h

## Purpose
This header exposes the Tiny RCU implementation interface for uniprocessor or size-constrained builds. It supplies the same public shape expected by generic RCU users while many operations become trivial because there is only one CPU.

## Important APIs/Data Structures
`struct rcu_gp_oldstate` stores the normal grace-period state. Helpers include `get_state_synchronize_rcu_full()`, `start_poll_synchronize_rcu_full()`, `poll_state_synchronize_rcu_full()`, expedited aliases, `cond_synchronize_rcu*()`, `synchronize_rcu_expedited()`, `rcu_qs()`, `rcu_softirq_qs()`, `rcu_note_context_switch()`, `rcu_needs_cpu()`, and CPU hotplug no-op macros.

## Control Flow
Tiny RCU maps full old-state tracking to a single `rgos_norm` value. Polling helpers wrap the scalar RCU state APIs. Expedited synchronization delegates to normal synchronization. Quiescent-state reporting is simplified: context switches call `rcu_qs()` and task-RCU quiescent-state reporting, while many Tree RCU hooks return constants or no-op.

## Dependencies
The header uses `HZ` from `asm/param.h`, generic RCU declarations from surrounding include order, scheduler task state, and task-RCU helper availability for `rcu_tasks_qs()`.

## Integration Points
Generic kernel code can include this header through the RCU selection layer and still call Tree-like hooks. CPU hotplug integration points are defined as `NULL` because Tiny RCU has no multi-CPU tree to update.

## Risks
The implementation assumptions are valid only for Tiny RCU configurations. Code that infers multi-CPU behavior from these no-op hooks would be wrong. The simplified `cond_synchronize_rcu()` only calls `might_sleep()`, relying on Tiny RCU grace-period semantics.

## Test/Build Signals
Build signals are Tiny RCU kernel configurations and call sites shared with Tree RCU. Runtime signals include quiescent-state accounting, stall-check timing through `rcu_jiffies_till_stall_check()`, and absence of unresolved Tree RCU hotplug symbols.
