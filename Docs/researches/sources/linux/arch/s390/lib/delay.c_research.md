# Research: sources/linux/arch/s390/lib/delay.c

## Purpose
This file implements the architecture delay primitives for s390: an instruction-count delay loop plus microsecond and nanosecond delays based on the monotonic TOD clock.

## Important APIs/Data Structures
The exported APIs are `__delay()`, `__udelay()`, and `__ndelay()`. `delay_loop()` is the internal helper that waits until a computed TOD-clock deadline passes.

## Control Flow
`__delay()` performs a simple branch-on-count loop without promising real elapsed time. `__udelay()` and `__ndelay()` convert the requested interval into TOD-clock units, then call `delay_loop()`, which repeatedly polls `get_tod_clock_monotonic()` until `tod_after()` reports the target time reached.

## Dependencies
It depends on s390 TOD/timex helpers, `do_div()` for nanosecond scaling, and generic `cpu_relax()` while spinning.

## Integration Points
These are the standard architecture hooks used by generic kernel delay macros and any s390 code that needs busy-wait timing.

## Risks
Busy-wait delays always carry accuracy and CPU-burn tradeoffs. The comments explicitly warn that `__delay()` is only a loop count, not a timing contract. TOD conversion constants are architecture-specific and must remain aligned with TOD clock semantics.

## Test/Build Signals
These functions are always built as core s390 library code. Validation is largely indirect through kernel timing behavior and any generic delay calibration or driver timing expectations.
