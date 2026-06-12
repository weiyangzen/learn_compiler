# Research: sources/linux/drivers/cpuidle/governors/teo.c

## Purpose
Implements the Timer Events Oriented (TEO) cpuidle governor, which biases state selection using observed relationships between timer wakeups, non-timer intercepts, and idle-state target residencies.

## Important APIs/Data Structures
- `struct teo_bin`: per-bin `hits` and `intercepts` metrics.
- `struct teo_cpu`: per-CPU state containing bins, timer sleep length, tick-intercept tracking, and short-idle history.
- `teo_decay()`, `teo_update()`, `teo_find_shallower_state()`, `teo_select()`, `teo_reflect()`, `teo_enable_device()`.
- Shared thresholds from `gov.h` plus local `LATENCY_THRESHOLD_NS`, `PULSE`, and `DECAY_SHIFT`.

## Control Flow
After each wakeup, `teo_update()` decays metrics, maps both the predicted sleep length and measured residency into target-residency bins, and updates hit/intercept counters. `teo_select()` begins from the deepest enabled state allowed by latency constraints, compares aggregate hits versus intercepts in shallower bins, potentially walks back to a shallower state, then optionally consults the actual next timer event before deciding whether to stop the tick. Reflection triggers the post-wakeup update for the CPU.

## Dependencies
Depends on cpuidle core residency/tick accounting, scheduler clock/tick helpers, and consistent driver target-residency ordering.

## Integration Points
Registers as a general cpuidle governor through `cpuidle_register_governor()`. It uses only cpuidle core metadata and does not depend on platform-specific callbacks.

## Risks
TEO assumes timer events dominate many wake patterns; on interrupt-heavy systems that assumption may weaken. Because its metrics are bin-aligned to driver target residencies, poor driver metadata directly degrades its decisions.

## Test/Build Signals
Built with `CONFIG_CPU_IDLE_GOV_TEO`. Useful coverage includes timer-heavy workloads, frequent short intercepts, and latency-constrained operation to confirm tick-stop and shallower-state fallback decisions.
