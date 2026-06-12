# Research: sources/linux/drivers/cpufreq/cpufreq_governor.c

## Purpose
This file provides the shared implementation for demand-based switching (DBS) governors such as `ondemand` and `conservative`. It handles common tunables, load calculation, update hooks, per-policy object lifetime, and workqueue scheduling.

## Important APIs/Data Structures
- `DEFINE_PER_CPU(struct cpu_dbs_info, cpu_dbs)` stores per-CPU idle/load bookkeeping and scheduler update hooks for all DBS governors.
- `struct dbs_data` and `struct policy_dbs_info` come from `cpufreq_governor.h` and are managed here across global/per-policy governor instances.
- Exported entry points include `sampling_rate_store()`, `gov_update_cpu_data()`, `dbs_update()`, `cpufreq_dbs_governor_init()/exit()/start()/stop()/limits()`.
- Internal helpers such as `dbs_work_handler()`, `dbs_irq_work()`, and `dbs_update_util_handler()` bridge scheduler utilization callbacks to process-context governor evaluation.

## Control Flow
- `cpufreq_dbs_governor_init()` allocates the governor-specific `policy_dbs_info`, attaches or creates `dbs_data`, calls the governor's `->init()` hook, computes an initial sampling rate from transition delay, and instantiates the sysfs kobject for tunables.
- `cpufreq_dbs_governor_start()` captures initial idle/nice accounting for all CPUs in the policy, calls the governor-specific `->start()` hook, computes the initial delay, and installs scheduler update-util hooks through `gov_set_update_util()`.
- Scheduler callbacks land in `dbs_update_util_handler()`, which rate-limits samples, serializes shared policies with `work_count`, and enqueues `irq_work`.
- `dbs_irq_work()` schedules `dbs_work_handler()` on the current CPU, and `dbs_work_handler()` locks `policy_dbs->update_mutex`, invokes the governor's `gov_dbs_update()` callback, updates the next sample delay, then reopens the queueing window.
- `dbs_update()` is the core load estimator. It reads per-CPU idle/nice time deltas, preserves burst responsiveness after long idle windows, tracks `idle_periods`, and returns the maximum load across CPUs in the policy.
- `cpufreq_dbs_governor_limits()` serializes against work, refreshes current frequency if needed, invokes governor-specific `->limits()`, and if the current rate is outside min/max forces a synchronous target update.
- `cpufreq_dbs_governor_stop()` removes update-util hooks and flushes pending work before the policy is torn down; `cpufreq_dbs_governor_exit()` drops attribute-set usage and frees per-policy state.

## Dependencies
- Depends on `cpufreq_governor.h` for all shared structs, macros, and governor callback contracts.
- Uses scheduler cpufreq hooks from `<linux/sched/cpufreq.h>`, per-CPU idle stats from `get_cpu_idle_time()`/`kcpustat_field()`, and standard workqueue/irq_work primitives.
- Interacts with the cpufreq core for frequency queries and updates, especially `cpufreq_this_cpu_can_update()` and `__cpufreq_driver_target()`.

## Integration Points
- Governor-specific modules supply a `struct dbs_governor` with allocator/free/init/start/limits/update callbacks and optional sysfs groups; this file runs the shared lifecycle around them.
- Sysfs attribute handling is delegated to `cpufreq_governor_attr_set.c` via `governor_sysfs_ops` and the `gov_attr_set_*()` helpers.
- Scheduler utilization updates are the key integration boundary: cpufreq drivers exposing fast enough transition behavior let these governors react from utilization hooks instead of fixed timers.

## Risks
- Correctness depends on subtle memory ordering around `sample_delay_ns`, `last_sample_time`, `work_in_progress`, and `work_count`; weakening these barriers can cause duplicate work, stale delays, or lost updates on shared policies.
- `dbs_update()` intentionally bends load accounting after long idle periods to favor bursty workloads. Simplifying it can regress latency-sensitive wakeups.
- The global-versus-per-policy `dbs_data` sharing model is guarded by `gov_dbs_data_mutex` and `have_governor_per_policy()`. Changes here can easily produce use-after-free or duplicate-kobject bugs.
- `cpufreq_dbs_governor_limits()` may issue immediate target changes while work is also active, so lock ordering with governor-specific callbacks is critical.

## Test/Build Signals
- This file exports the symbols consumed directly by `cpufreq_ondemand.c`, `cpufreq_conservative.c`, and any future DBS governor.
- Runtime signals include creation of governor tunable directories, load-reactive frequency changes, and absence of duplicate or stalled work under shared-policy SMP load.
- Good regressions include changing `sampling_rate` live, hotplugging CPUs in a shared policy, testing nohz vs jiffy idle accounting, and verifying stop/exit flush all pending work.
