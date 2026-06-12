# Research: sources/linux/include/linux/delay.h

## Purpose
`delay.h` declares busy-wait and sleep-delay helpers, exposing calibrated loop delays, millisecond/microsecond sleep wrappers, and `fsleep()` for choosing an appropriate delay mechanism.

## Important APIs/data structures
Global calibration symbols are `loops_per_jiffy` and `lpj_fine`. Architecture-specific primitives come from `asm/delay.h`, especially `udelay()`. APIs include `calibrate_delay()`, `calibrate_delay_is_known()`, weak `calibration_delay_done()`, `msleep()`, `msleep_interruptible()`, `usleep_range_state()`, `usleep_range()`, `usleep_range_idle()`, `ssleep()`, and `fsleep()`. Macros define `MAX_UDELAY_MS` and `USLEEP_RANGE_UPPER_BOUND`.

## Control flow
Busy waits use calibrated loop counts through architecture delay primitives. `mdelay()` expands to a constant-friendly `udelay()` call for short constants or loops in one-millisecond chunks for longer values. `fsleep()` uses `udelay()` for very short delays, `usleep_range()` for intermediate delays where `msleep()` slack is too large, and `msleep()` for longer delays.

## Dependencies
It depends on math helpers, scheduler task states, jiffies timing constants, and architecture delay implementation.

## Integration points
Device drivers and core code include this header when hardware timing requires either precise busy waits or scheduler sleeps. The idle variant integrates with scheduler load accounting by using `TASK_IDLE`.

## Risks
Busy waits waste CPU and can overflow or stall if used for long intervals; the header explicitly warns to prefer sleep/refactoring where possible. `fsleep()` behavior depends on timer granularity and high-resolution timer configuration.

## Test/build signals
Build signal is architecture-provided delay primitives compiling with generic wrappers. Runtime signals include delay calibration at boot, driver timing tests, and verifying `fsleep()` selects acceptable timing ranges for short, intermediate, and long waits.
