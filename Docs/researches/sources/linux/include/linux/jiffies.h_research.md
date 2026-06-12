# Research: sources/linux/include/linux/jiffies.h

## Purpose
`jiffies.h` defines kernel tick-time constants, wrap-safe comparison macros, global jiffies declarations, and conversions between jiffies and real-time units. It is a core timing contract for drivers and kernel subsystems.

## Important APIs and Data Structures
The header exports `jiffies`, `jiffies_64`, `get_jiffies_64()`, `SHIFT_HZ`, `LATCH`, `TICK_USEC`, `INITIAL_JIFFIES`, and `MAX_JIFFY_OFFSET`. Important macros include `time_after()`, `time_before()`, `time_after_eq()`, `time_in_range()`, 64-bit variants, and `time_is_*_jiffies()` helpers. Conversion APIs include `jiffies_to_msecs()`, `jiffies_to_usecs()`, `msecs_to_jiffies()`, `usecs_to_jiffies()`, `timespec64_to_jiffies()`, and clock/sysctl conversion helpers.

## Control Flow
Compile-time `HZ` ranges choose `SHIFT_HZ` and scaling constants. Comparison macros cast differences to signed types so wraparound remains correct. Conversion helpers choose simple arithmetic for friendly `HZ` values and fallback scaled math for generic cases, saturating oversized inputs to `MAX_JIFFY_OFFSET`.

## Dependencies
Dependencies include cacheline annotations, limits, math64, minmax, time/timex types, generated time constants, vdso jiffies declarations, and architecture `HZ` from `asm/param.h`.

## Integration Points
Timers, wait queues, drivers, sysctl handlers, scheduler accounting, and timeout code use these helpers. `get_jiffies_64()` hides 32-bit non-atomic reads behind an architecture-specific implementation when needed.

## Risks
Direct relational comparisons of jiffies are wrap bugs; callers must use the provided macros. Large unit conversions can overflow if bypassing helpers. `jiffies_64` must not be read directly on 32-bit systems without protection.

## Test/Build Signals
Build signals include valid `HZ` configuration and generated `timeconst.h`. Runtime signals include timer wrap tests, timeout saturation tests, sysctl jiffies conversion behavior, and 32-bit builds validating `get_jiffies_64()` sequencing.
