# Research: sources/linux/drivers/gpu/drm/i915/i915_jiffies.h

## Purpose
This header provides a small timeout conversion helper for i915 code that wants a nonzero jiffies timeout from millisecond input.

## Important APIs and Data Structures
`msecs_to_jiffies_timeout(unsigned int m)` wraps `msecs_to_jiffies()` and returns `min(MAX_JIFFY_OFFSET, j + 1)`.

## Control Flow
The helper converts milliseconds to jiffies, adds one tick to avoid an immediate timeout from truncation or zero conversion, and clamps the result to `MAX_JIFFY_OFFSET`.

## Dependencies
It depends on `<linux/jiffies.h>` and kernel `min_t()`.

## Integration Points
i915 wait paths can use this instead of open-coding timeout rounding when a timeout should represent "at least this many milliseconds" rather than possibly zero ticks.

## Risks
Adding one jiffy changes exact timeout behavior and can extend waits slightly. Callers that intentionally need zero for nonblocking behavior should not use this helper.

## Test/Build Signals
Compile coverage is enough for the inline helper. Unit-style validation should cover zero, small millisecond values, and values near `MAX_JIFFY_OFFSET`.
