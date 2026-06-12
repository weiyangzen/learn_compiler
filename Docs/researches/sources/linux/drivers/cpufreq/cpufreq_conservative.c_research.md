# Research: sources/linux/drivers/cpufreq/cpufreq_conservative.c

## Purpose
This file implements the `conservative` governor, a demand-based dynamic governor that changes frequency in smaller incremental steps than `ondemand`, favoring smoother scaling and lower power draw.

## Important APIs/Data Structures
- `struct cs_policy_dbs_info` extends `policy_dbs_info` with `down_skip` and `requested_freq`, which track deferred downscaling and the governor's last requested rate.
- `struct cs_dbs_tuners` holds conservative-specific tunables: `down_threshold` and `freq_step`.
- The governor instance is `cs_governor`, a `struct dbs_governor` initialized with the common DBS callbacks from `cpufreq_governor.c`.
- Sysfs attributes are declared through the governor helper macros: `sampling_rate`, `sampling_down_factor`, `up_threshold`, `ignore_nice_load`, `down_threshold`, and `freq_step`.

## Control Flow
- `cs_init()` allocates and seeds tuner defaults, wiring common DBS fields like `up_threshold` and `sampling_down_factor`.
- `cpufreq_dbs_governor_init()` in the shared governor layer allocates `cs_policy_dbs_info`, attaches shared/global `dbs_data`, and creates the governor sysfs object.
- `cs_start()` seeds per-policy state from `policy->cur`, while periodic work eventually calls `cs_dbs_update()`.
- `cs_dbs_update()` first computes load via shared `dbs_update()`, then adjusts `requested_freq` upward in `freq_step` increments when load exceeds `up_threshold`, or downward when load drops below `down_threshold` after `sampling_down_factor` periods. Idle-period collapsing from the shared layer can reduce more than one step at once.
- `cs_limits()` just resets `requested_freq` to `policy->cur` after external limit changes to avoid stale frequency targets.
- Module registration uses `cpufreq_governor_init()`/`cpufreq_governor_exit()` on the conservative governor object.

## Dependencies
- Depends on the demand-based governor common layer in `cpufreq_governor.c` and definitions/macros in `cpufreq_governor.h`.
- Calls `dbs_update()`, `gov_update_cpu_data()`, and `__cpufreq_driver_target()` from the shared cpufreq governor/core infrastructure.
- Uses slab allocation and sysfs attribute plumbing provided by the common governor helpers.

## Integration Points
- Plugged into the cpufreq core as a normal `struct cpufreq_governor`; policies selecting `"conservative"` will invoke the shared DBS init/start/stop/limits hooks with this governor-specific behavior.
- Shares sysfs governor-attribute lifetime with `cpufreq_governor_attr_set.c`, so one tunable set may be global or per-policy depending on the driver flags.
- Frequency changes are applied through the cpufreq core, so notifier chains, stats, and tracing are handled outside this file.

## Risks
- The governor remembers `requested_freq`; if limits change and `cs_limits()` is skipped or broken, future updates can overshoot new caps or oscillate.
- `freq_step == 0` is explicitly allowed and effectively disables active scaling. That is user-visible and can look like a governor malfunction if not understood.
- Threshold validation depends on ordering between `up_threshold` and `down_threshold`; sysfs write regressions can create impossible tuning states.
- Like other DBS governors, concurrency relies on the shared workqueue/update-util locking in `cpufreq_governor.c`; changes here must preserve that contract.

## Test/Build Signals
- Builds as a governor module/object via the cpufreq governor infrastructure and exports no extra symbols of its own.
- Functional signals are the sysfs tunables under the governor kobject and the expected stepped behavior under alternating high/low utilization.
- Good regression checks include limit changes during load, `ignore_nice_load` updates, zero/nonzero `freq_step`, and shared-policy systems where multiple CPUs feed one policy.
