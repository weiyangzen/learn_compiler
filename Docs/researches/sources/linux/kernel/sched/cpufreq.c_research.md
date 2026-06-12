# Research: sources/linux/kernel/sched/cpufreq.c

## Purpose
`cpufreq.c` provides the small scheduler-side hook layer that lets cpufreq governors receive utilization updates from scheduler code. It also decides whether the current CPU is allowed to update a cpufreq policy.

## Important APIs/Data Structures
- `DEFINE_PER_CPU(struct update_util_data __rcu *, cpufreq_update_util_data)` stores one RCU-protected update hook per CPU.
- `cpufreq_add_update_util_hook()` installs a callback and data pointer for a CPU.
- `cpufreq_remove_update_util_hook()` clears a CPU's callback pointer.
- `cpufreq_this_cpu_can_update()` checks whether the local CPU may update a policy, including `dvfs_possible_from_any_cpu` support.

## Control Flow
A governor registers an `update_util_data` object with `cpufreq_add_update_util_hook()`, which validates non-null data and callback, checks that the per-CPU slot is empty, stores the callback in the object, and publishes it with RCU assignment. Scheduler update paths can then dereference the per-CPU pointer and call the callback from RCU-sched read-side critical sections. Governor stop paths call `cpufreq_remove_update_util_hook()` and must wait for RCU before freeing the old data. `cpufreq_this_cpu_can_update()` returns true when the local CPU belongs to the policy mask or when the policy supports remote DVFS updates and the local CPU still has a registered update hook.

## Dependencies
The file depends on scheduler internals, RCU pointer publication, per-CPU storage, cpufreq policy masks, `smp_processor_id()`, and the cpufreq driver's `dvfs_possible_from_any_cpu` capability.

## Integration Points
- The schedutil governor in `cpufreq_schedutil.c` installs these hooks for each policy CPU.
- Scheduler utilization update sites call through the per-CPU hook to notify cpufreq.
- Slow and fast switch policy code uses `cpufreq_this_cpu_can_update()` to avoid invalid cross-CPU driver calls and stale updates from CPUs going offline.

## Risks
Callbacks are invoked under scheduler/RCU context and must not sleep. Installing over a non-null hook is rejected with `WARN_ON`, so governor lifecycle must pair add/remove exactly. Removing a hook does not itself synchronize with readers; freeing hook memory without `synchronize_rcu()` or equivalent callback can use-after-free. Remote update permission depends on a local hook still being present, which matters during CPU offline.

## Test/Build Signals
Build coverage needs `CONFIG_CPU_FREQ` scheduler integration. Runtime checks should start and stop governors repeatedly, verify no duplicate hook warnings, exercise policy updates from local and permitted remote CPUs, confirm callbacks stop after removal and RCU synchronization, and test CPU hotplug with `dvfs_possible_from_any_cpu` drivers.
