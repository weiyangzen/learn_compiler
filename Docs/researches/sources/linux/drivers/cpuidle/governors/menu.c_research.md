# Research: sources/linux/drivers/cpuidle/governors/menu.c

## Purpose
Implements the `menu` cpuidle governor, which predicts idle duration using timer information plus history-based correction factors and a repeating-interval detector.

## Important APIs/Data Structures
- `struct menu_device`: per-CPU predictor state, including correction factors, interval history, and tick wakeup tracking.
- Constants such as `BUCKETS`, `INTERVALS`, `DECAY`, and `MAX_INTERESTING` tune the predictor.
- `which_bucket()`, `get_typical_interval()`, `menu_select()`, `menu_update()`, `menu_reflect()`, and `menu_enable_device()`.

## Control Flow
The governor maintains per-CPU correction factors indexed by rough idle-duration magnitude and an eight-sample interval history. `menu_select()` estimates the next idle duration using the closest timer event, optional repeat-interval detection, and stored correction factors, applies latency limits, decides whether the scheduler tick can be stopped, and picks the deepest state whose target residency fits the adjusted prediction. `menu_reflect()` marks the CPU for update, and `menu_update()` folds the actual residency back into the predictor state after wakeup.

## Dependencies
Depends on cpuidle core device accounting, scheduler statistics, hrtimer/tick helpers, and shared thresholds from `gov.h`.

## Integration Points
Registers as a cpuidle governor and uses only generic cpuidle metadata. It is typically one of the default general-purpose governors selected by governor registration/rating logic.

## Risks
This governor is heuristic-heavy: prediction quality depends on timer accuracy, repeatability of workloads, and good target residency values from drivers. Mis-predictions affect both power and latency and can also lead to overly aggressive tick stopping or insufficiently deep states.

## Test/Build Signals
Built with `CONFIG_CPU_IDLE_GOV_MENU`. Validation should cover timer-dominated idle, bursty interrupt-driven workloads, and repeating-interval devices to exercise both prediction paths.
