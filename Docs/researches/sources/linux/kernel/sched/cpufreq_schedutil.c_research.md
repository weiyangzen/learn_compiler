# Research: sources/linux/kernel/sched/cpufreq_schedutil.c

## Purpose
`cpufreq_schedutil.c` implements the `schedutil` cpufreq governor. It converts scheduler utilization, deadline bandwidth pressure, uclamp constraints, SCX performance targets, and IO-wait boosts into cpufreq driver requests through fast-switch, adjust-performance, or deferred kthread paths.

## Important APIs/Data Structures
- `struct sugov_tunables` contains governor sysfs attributes, primarily `rate_limit_us`.
- `struct sugov_policy` tracks one cpufreq policy, tunables, update locking, cached/next frequencies, rate-limit state, slow-switch work, and limit-change flags.
- `struct sugov_cpu` is per CPU hook state: `update_util`, owning policy, IO-wait boost state, last update time, current utilization, and bandwidth minimum.
- Update callbacks are `sugov_update_single_freq()`, `sugov_update_single_perf()`, and `sugov_update_shared()`.
- Governor lifecycle methods are `sugov_init()`, `sugov_exit()`, `sugov_start()`, `sugov_stop()`, and `sugov_limits()`.
- Exported helpers include `sugov_effective_cpu_perf()` and `sugov_is_governor()`.

## Control Flow
Initialization enables fast switching if available, allocates a `sugov_policy`, creates a deadline-scheduled worker thread for slow-switch policies, attaches global or per-policy tunables, and rebuilds energy-aware sched domains. Start chooses an update callback based on shared policy state, fast-switch support, and `adjust_perf` capability, then registers one scheduler utilization hook per policy CPU.

On each scheduler update, schedutil first checks whether the current CPU may update the policy and whether rate limiting, limit changes, or deadline bandwidth require a new decision. It updates IO-wait boost state, reads effective CPU utilization, applies bandwidth minima and capacity scaling, computes a raw target through `map_util_freq()` or a performance request, and suppresses unchanged requests with cached values. Fast-switch policies call the driver directly under scheduler context. Slow-switch policies queue irq work that wakes a kthread worker to call `__cpufreq_driver_target()` under `work_lock`. Shared policies aggregate the maximum utilization across CPUs in the policy.

Limit changes apply policy limits immediately for slow-switch policies, then set `limits_changed` behind a write memory barrier so the next utilization callback recomputes frequency. Stop removes hooks, synchronizes RCU, drains irq/kthread work when needed, and exit tears down tunables, worker state, fast-switch state, and sched domains.

## Dependencies
The governor depends on cpufreq core APIs, scheduler utilization callbacks, RCU hook lifetime from `cpufreq.c`, kthreads, irq work, raw spinlocks, governor sysfs helpers, energy model sched-domain rebuilds, uclamp, deadline bandwidth reporting, architecture frequency and CPU capacity scaling, `effective_cpu_util()`, `map_util_freq()`, SCX hooks, and optional NOHZ idle-call heuristics.

## Integration Points
- Registered as cpufreq governor `schedutil` and optionally returned by `cpufreq_default_governor()`.
- Hooks into scheduler update_util callbacks through `cpufreq_add_update_util_hook()`.
- Feeds cpufreq drivers through `cpufreq_driver_fast_switch()`, `cpufreq_driver_adjust_perf()`, or `__cpufreq_driver_target()`.
- Uses deadline class bandwidth (`cpu_bw_dl()`), CFS utilization, uclamp, and SCX performance targets to compute requests.
- Exposes `/sys` governor tunable `rate_limit_us`.

## Risks
Fast-switch callbacks run in scheduler context and cannot sleep; slow-switch work must avoid missing queued updates while `work_in_progress` is toggled. `limits_changed` ordering relies on paired memory barriers with `sugov_should_update_freq()`. Shared policies serialize updates with `update_lock`, while single fast-switch paths rely on rq-lock serialization for the target CPU. IO-wait boost can over-request frequency if stale boosts are not reset, while NOHZ hold-frequency can delay downscaling. Governor stop must remove hooks and wait for RCU before per-CPU hook state can be reused safely.

## Test/Build Signals
Build coverage should include fast-switch and slow-switch drivers, `CPUFREQ_NEED_UPDATE_LIMITS`, `cpufreq_driver_adjust_perf()`, shared and single-CPU policies, `CONFIG_NO_HZ_COMMON`, `CONFIG_SCHED_CLASS_EXT`, and default schedutil governor builds. Runtime tests should verify rate limiting, sysfs `rate_limit_us`, IO-wait boost ramp/reset, policy limit changes, slow-switch worker draining, CPU hotplug, shared-policy aggregation, uclamp min/max behavior, deadline bandwidth frequency updates, and governor start/stop without RCU or duplicate-hook warnings.
