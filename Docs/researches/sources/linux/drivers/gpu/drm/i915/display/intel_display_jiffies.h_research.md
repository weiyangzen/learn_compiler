# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_jiffies.h

## Purpose
This small header provides display-specific jiffies helpers for timeout conversion and waiting for the remaining portion of a millisecond interval measured from a prior timestamp.

## Important APIs/Data Structures
- `msecs_to_jiffies_timeout(unsigned int m)`: converts milliseconds to jiffies and adds one tick, capped at `MAX_JIFFY_OFFSET`.
- `wait_remaining_ms_from_jiffies(unsigned long timestamp_jiffies, int to_wait_ms)`: sleeps uninterruptibly until the requested interval from a recorded timestamp has elapsed.

## Control Flow
The timeout helper calls `msecs_to_jiffies()`, adds one tick, and clamps. The wait helper snapshots current `jiffies` once, computes the target time from the original timestamp and converted timeout, and loops with `schedule_timeout_uninterruptible()` until the remaining jiffies are consumed.

## Dependencies
- `<linux/jiffies.h>` for jiffies, conversion helpers, `MAX_JIFFY_OFFSET`, `time_after()`, and scheduler timeout APIs.

## Integration Points
- Intended for display sequencing code that must preserve a minimum delay between event A and event B without restarting the full delay if event B is attempted late.
- The helper abstracts the common "wait remaining time" pattern for hardware timing requirements.

## Risks
- Sleeps uninterruptibly, so callers must not use it in atomic context or while holding locks that cannot sleep.
- Negative `to_wait_ms` values are accepted by the signature but not semantically meaningful; callers should pass validated positive intervals.
- The added jiffy is conservative but can extend waits slightly.

## Test/Build Signals
- Header-only compile coverage validates inline helper syntax.
- Runtime validation is timing-sensitive and should focus on call-site behavior, including not sleeping in atomic context.
