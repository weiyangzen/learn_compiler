# Research: sources/linux/drivers/cpufreq/cpufreq_ondemand.c

## Purpose
This file implements the `ondemand` governor, a load-responsive dynamic governor that jumps quickly toward high frequencies under load and scales proportionally downward when load falls, with optional powersave-bias modulation.

## Important APIs/Data Structures
- `struct od_policy_dbs_info` extends `policy_dbs_info` with `freq_lo`, high/low delay fields, and `sample_type` to support alternating hi/lo sub-samples when powersave bias is active.
- `struct od_dbs_tuners` currently holds the governor-specific `powersave_bias` value.
- `static struct od_ops od_ops` contains the active powersave-bias target calculator, overridable by external registration.
- `od_dbs_gov` is the `struct dbs_governor` instance exported to the cpufreq core through the `cpufreq_governor_init()` macro.
- Sysfs tunables include `sampling_rate`, `io_is_busy`, `up_threshold`, `sampling_down_factor`, `ignore_nice_load`, and `powersave_bias`.

## Control Flow
- `od_init()` allocates tuners, selects default thresholds based on NO_HZ availability, seeds `sampling_down_factor`, `ignore_nice_load`, `powersave_bias`, and the architecture-specific `io_is_busy` default.
- `cpufreq_dbs_governor_start()` in the shared layer eventually drives `od_start()`, which resets sample state and clears low-frequency modulation state.
- Periodic governor work reaches `od_dbs_update()`. On normal samples it calls `od_update()`, which computes load via `dbs_update()`, raises frequency to max when load exceeds `up_threshold`, or computes a proportional target between min and max otherwise.
- When powersave bias is enabled, `generic_powersave_bias_target()` converts the selected rate into a high/low frequency pair plus dwell times. `od_dbs_update()` then alternates between `OD_NORMAL_SAMPLE` and `OD_SUB_SAMPLE`, issuing a later low-frequency transition before returning to normal sampling.
- Sysfs writes directly update tunables and, for `io_is_busy` or `ignore_nice_load`, refresh stored CPU idle snapshots via `gov_update_cpu_data()`. Updating `sampling_down_factor` resets all per-policy `rate_mult` values.
- External code may replace the powersave-bias algorithm through `od_register_powersave_bias_handler()` and restore the generic one through `od_unregister_powersave_bias_handler()`.

## Dependencies
- Built on the common DBS governor layer from `cpufreq_governor.c` and the shared definitions in `cpufreq_ondemand.h`.
- Uses cpufreq core helpers such as `__cpufreq_driver_target()`, frequency-table lookup helpers, scheduler cpufreq hooks, and online CPU iteration.
- Pulls in tick/nohz status and x86-specific I/O-busy heuristics through `od_should_io_be_busy()`.

## Integration Points
- Registered as the `ondemand` governor and selected by policy/governor sysfs through the cpufreq core.
- External drivers or platform code can plug a custom powersave-bias handler through the exported registration symbols, letting them influence ondemand target selection without reimplementing the governor.
- Uses the shared governor attribute-set infrastructure, so tunables may be per-policy or global depending on driver flags.

## Risks
- The alternating high/low dwell logic for powersave bias is stateful; mistakes around `sample_type`, `freq_lo`, and returned delay values can trap the governor at the wrong phase or frequency.
- `io_is_busy` materially changes load accounting. Incorrect defaults or runtime updates can skew the governor aggressively upward on I/O-heavy workloads.
- The governor intentionally jumps to max above `up_threshold`; tuning or code changes around `rate_mult` and proportional fallback can quickly create oscillation or sluggishness.
- External override of `od_ops.powersave_bias_target` is global state. Misordered register/unregister sequences could affect every ondemand policy in the system.

## Test/Build Signals
- Build success depends on the DBS shared layer and ondemand header contracts remaining aligned.
- Runtime signals include the `ondemand` sysfs tunables, aggressive upscaling under CPU load, and observable high/low modulation when `powersave_bias` is nonzero.
- Useful regressions include toggling `powersave_bias` live, exercising custom bias-handler registration, testing on NO_HZ and non-NOHZ kernels, and shared-policy SMP systems with concurrent utilization updates.
