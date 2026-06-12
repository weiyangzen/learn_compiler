# Research: sources/linux/drivers/cpuidle/governors/gov.h

## Purpose
Provides shared timing thresholds used by multiple cpuidle governors.

## Important APIs/Data Structures
- `RESIDENCY_THRESHOLD_NS`: 15 microseconds, used to decide when timer-event analysis is worthwhile.
- `SAFE_TIMER_RANGE_NS`: two scheduler ticks, used to avoid reselection churn after tick-stop decisions.

## Control Flow
No runtime logic. It is a small common-constants header.

## Dependencies
Depends on `NSEC_PER_USEC` and `TICK_NSEC` definitions from standard kernel timing headers included by users.

## Integration Points
Included by `menu.c` and `teo.c` in this subset. It centralizes common governor heuristics so those implementations reason about similar timer ranges.

## Risks
Changing these constants shifts governor behavior globally and can alter both performance and power characteristics without touching the main algorithms.

## Test/Build Signals
Compile-time inclusion is the only direct signal. Behavioral validation comes indirectly through menu/TEO governor idle-state choices around timer-bound workloads.
