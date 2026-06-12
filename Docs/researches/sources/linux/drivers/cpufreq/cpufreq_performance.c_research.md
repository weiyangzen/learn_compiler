# Research: sources/linux/drivers/cpufreq/cpufreq_performance.c

## Purpose
This file implements the `performance` governor, the simplest cpufreq governor: it always drives the policy to the maximum allowed frequency.

## Important APIs/Data Structures
- `cpufreq_gov_performance` is a `struct cpufreq_governor` named `"performance"`.
- `cpufreq_gov_performance_limits()` is the only behavioral callback and calls `__cpufreq_driver_target(policy, policy->max, CPUFREQ_RELATION_H)`.
- The governor is marked with `CPUFREQ_GOV_STRICT_TARGET`, telling the core that its frequency choice is exact rather than advisory.

## Control Flow
- On governor selection, the cpufreq core initializes and starts the governor; the meaningful work here happens in `cpufreq_gov_performance_limits()`.
- Every policy-limit update immediately requests the current policy maximum.
- Default/fallback governor hooks are conditionally exported for configurations that select performance as the default or compile it built-in.

## Dependencies
- Depends only on the cpufreq core API in `<linux/cpufreq.h>` plus module/init infrastructure.
- Frequency transition notifications, tracing, and stats are handled by the cpufreq core after `__cpufreq_driver_target()` returns.

## Integration Points
- Registered with the cpufreq core through `cpufreq_governor_init()` and selectable through `scaling_governor`.
- Can serve as both the configured default governor and the fallback governor for platforms that disallow dynamic switching.

## Risks
- There is very little local complexity, but behavior depends on the cpufreq core's policy limits being correct; if thermal/QoS caps are wrong, the governor will faithfully drive to the wrong maximum.
- Because it uses strict targeting, drivers that cannot realize exact limits may expose more visible mismatch here than with dynamic governors.

## Test/Build Signals
- Build signal is straightforward: the object links only against the cpufreq governor API.
- Runtime signal is immediate: selecting `performance` should pin `policy->cur` at `policy->max` subject to hardware/thermal limits.
- Good regressions include governor switching, thermal throttling while performance is active, and fallback-governor selection on `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING` systems.
