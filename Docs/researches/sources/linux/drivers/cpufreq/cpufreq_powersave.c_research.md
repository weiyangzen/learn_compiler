# Research: sources/linux/drivers/cpufreq/cpufreq_powersave.c

## Purpose
This file implements the `powersave` governor, the mirror image of `performance`: it always drives the policy to the minimum allowed frequency.

## Important APIs/Data Structures
- `cpufreq_gov_powersave` is a `struct cpufreq_governor` named `"powersave"`.
- `cpufreq_gov_powersave_limits()` is the only functional callback and requests `policy->min` through `__cpufreq_driver_target(policy, policy->min, CPUFREQ_RELATION_L)`.
- The governor also carries the `CPUFREQ_GOV_STRICT_TARGET` flag.

## Control Flow
- After the cpufreq core selects this governor, all meaningful behavior is in `cpufreq_gov_powersave_limits()`, which re-applies the current minimum on startup and on every limit change.
- If configured, the file also exposes `cpufreq_default_governor()` returning this governor.

## Dependencies
- Depends on the cpufreq core governor API and normal module/init support only.
- Transition notifiers, tracing, and stats are delegated to the core around `__cpufreq_driver_target()`.

## Integration Points
- Registered with the cpufreq core via `cpufreq_governor_init()` and available through governor sysfs selection.
- Often used as a deterministic low-frequency policy when dynamic governors are not desired.

## Risks
- Like `performance`, local complexity is minimal; the main risk is surprising users when external QoS or driver limits raise `policy->min`, because powersave will then pin to that constrained minimum rather than the hardware floor.
- Strict targeting means driver rounding behavior is more visible and can expose mismatches between advertised and actual low-end frequencies.

## Test/Build Signals
- Build signal is simple linkage against the cpufreq governor API.
- Runtime signal is immediate: selecting `powersave` should push the policy to `policy->min` and keep it there across limit refreshes.
- Useful regressions include governor switching, hotplug, and interactions with minimum-frequency QoS requests.
