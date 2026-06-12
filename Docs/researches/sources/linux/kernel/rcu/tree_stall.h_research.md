# Research: sources/linux/kernel/rcu/tree_stall.h

## Purpose
`tree_stall.h` implements normal Tree RCU CPU stall detection, reporting, panic policy, sysfs/sysctl controls, forward-progress diagnostics, and optional stall notifier chains. It is internal RCU code that turns long-running grace periods into actionable kernel diagnostics.

## Important APIs/Data Structures
- Stall policy globals include `rcu_cpu_stall_timeout`, `rcu_exp_cpu_stall_timeout`, `rcu_cpu_stall_suppress`, `rcu_cpu_stall_ftrace_dump`, `rcu_cpu_stall_cputime`, `rcu_exp_stall_task_details`, `sysctl_panic_on_rcu_stall`, and `sysctl_max_rcu_stall_to_panic`.
- `rcu_jiffies_till_stall_check()` and `rcu_exp_jiffies_till_stall_check()` clamp configured stall timeouts and return jiffy delays.
- `record_gp_stall_check_time()` initializes per-GP stall deadlines in `rcu_state.gp_start`, `jiffies_stall`, `jiffies_resched`, and force-QS snapshots.
- `check_cpu_stall()` is the main detector that compares jiffies and GP sequence snapshots under memory barriers.
- `print_cpu_stall()` and `print_other_cpu_stall()` print self-detected and remotely detected stall reports.
- `show_rcu_gp_kthreads()`, `rcu_fwd_progress_check()`, and `rcu_check_boost_fail()` are exported diagnostic/forward-progress helpers.
- Optional `rcu_stall_chain_notifier_register()`, `rcu_stall_chain_notifier_unregister()`, and `rcu_stall_notifier_call_chain()` provide an atomic notifier chain when enabled.

## Control Flow
At init, the file registers sysctls, optional sysfs stall count, a panic notifier that suppresses further stall warnings during panic, and an optional sysrq key for RCU tree dumps. Each new GP calls `record_gp_stall_check_time()` and each CPU snapshots tick/softirq counters with `zero_cpu_stall_ticks()`.

Periodic RCU checking calls `check_cpu_stall()` with interrupts disabled. The detector first exits for suppressed warnings or absent GPs, then reads `gp_seq`, `jiffies_stall`, `gp_start`, and `gp_seq` again with barriers to avoid false positives across GP transitions. If the deadline has passed, it atomically claims reporting by replacing `jiffies_stall`, checks for guest pause false positives, increments the sysfs counter, calls the notifier chain, and chooses self or other-CPU reporting.

Self reports print current CPU state, GP age, callback counts, kthread starvation state, and stacks before requesting reschedule. Other-CPU reports iterate leaf `rcu_node` structures, print stalled CPUs and blocked tasks, dump target CPU stacks, optionally dump detailed task blockers, and force a quiescent-state scan. Both paths can dump ftrace and call `panic_on_rcu_stall()`.

Forward-progress helpers report GP-kthread state, per-node masks, NOCB state, RCU Tasks state, and queued callbacks. `rcu_fwd_progress_check()` is intended for torture/OOM-style checks to explain whether RCU has failed to start or complete a GP.

## Dependencies
- Tree RCU state in `rcu_state`, per-CPU `rcu_data`, and hierarchy `rcu_node` masks and GP sequences.
- Scheduler/task diagnostics: `sched_show_task()`, `dump_cpu_task()`, task state, CPU online state, kthread wakeups, and context-tracking state.
- Kernel logging, emergency console sections, sysctl, sysfs, sysrq, panic notifiers, ftrace dump hooks, KVM guest-pause detection, CSD-lock checks, and BPF scheduler stall hooks.
- Optional preemptible RCU blocked-reader lists and optional RCU CPU stall notifier configuration.

## Integration Points
- GP start and force-QS loops call the timing setup and detector helpers.
- RCU stall module parameters are defined in `update.c`, while this file consumes them for policy and reporting.
- Stall reports call into NOCB diagnostics, RCU Tasks diagnostics, kthread state, CPU stack dumping, and callback counters.
- `rcutorture` and lock-torture can call exported forward-progress helpers.
- Sysfs exposes `/sys/kernel/rcu_stall_count` when enabled; sysctl exposes panic-on-stall controls under `kernel`.

## Risks
- Stall detection is intentionally lock-light and races with GP start/end; missing memory barriers or sequence checks can create false positives.
- Printing while holding raw locks or during emergency console output can itself worsen latency, so the code must use bounded task sampling and watchdog touches.
- Panic-on-stall policy can convert diagnostic warnings into system termination; max-stall counting and scheduler recovery hooks must run before panic.
- VM pause, stopped ticks, stuck CSD locks, and starved GP/rcuc kthreads can mimic RCU bugs and require careful filtering.
- Optional stall notifiers can suppress or alter warning behavior and are guarded by explicit warnings when registered.

## Test/Build Signals
- PROVE_RCU builds add timeout slack and enable GP-start stall warnings, so both debug and non-debug configurations should be covered.
- RCU torture stall-injection tests should exercise self, remote, blocked-task, ftrace-dump, sysrq, and forward-progress paths.
- Sysctl/sysfs tests should verify timeout clamping, panic controls, and stall-count increments.
- Virtualization tests should verify `kvm_check_and_clear_guest_paused()` suppresses host-pause false positives.
- Builds should cover `CONFIG_PREEMPT_RCU`, `CONFIG_SYSFS`, `CONFIG_SYSCTL`, `CONFIG_RCU_CPU_STALL_NOTIFIER`, and no-notifier variants.
