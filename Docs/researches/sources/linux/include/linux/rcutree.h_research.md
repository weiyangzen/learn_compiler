# Research: sources/linux/include/linux/rcutree.h

## Purpose
This header declares the Tree RCU implementation interface for scalable SMP RCU. It provides grace-period state polling, expedited synchronization, quiescent-state reporting, scheduler lifecycle hooks, CPU hotplug hooks, and boot/watch state queries.

## Important APIs/Data Structures
`struct rcu_gp_oldstate` stores normal and expedited grace-period state in `rgos_norm` and `rgos_exp`. Key APIs include `rcu_note_context_switch()`, `rcu_softirq_qs()`, `synchronize_rcu_expedited()`, `rcu_barrier()`, `start_poll_synchronize_rcu*()`, `poll_state_synchronize_rcu*()`, `cond_synchronize_rcu*()`, `rcu_scheduler_starting()`, `rcu_is_watching()`, and hotplug functions such as `rcutree_prepare_cpu()` and `rcutree_report_cpu_dead()`.

## Control Flow
Tree RCU exposes asynchronous grace-period state through normal and expedited counters. `same_state_synchronize_rcu_full()` compares both fields bitwise. Virtual context-switch notification wraps `rcu_note_context_switch(false)` and must be called with interrupts disabled. Hotplug callbacks prepare, online, offline, dying, and dead CPU transitions when CPU hotplug is enabled.

## Dependencies
The header depends on scheduler task declarations, RCU core implementation objects, CPU hotplug configuration, `CONFIG_PROVE_RCU`, and preemptible RCU configuration.

## Integration Points
It integrates with scheduler context switching, softirq quiescent-state reporting, CPU hotplug, boot sequencing, expedited grace-period users, and subsystems that poll grace periods without blocking.

## Risks
Callers must treat `struct rcu_gp_oldstate` as opaque and cannot mix normal and expedited fields manually. Some hooks are conditional, so code must respect `CONFIG_HOTPLUG_CPU`, `CONFIG_PROVE_RCU`, and `CONFIG_PREEMPT_RCU`. Incorrect hotplug sequencing can strand callbacks or corrupt grace-period state.

## Test/Build Signals
Build signals include SMP Tree RCU, hotplug, preemptible RCU, and prove-RCU configurations. Runtime signals include CPU hotplug tests, expedited grace-period tests, RCU stall diagnostics, and scheduler boot/watch assertions.
