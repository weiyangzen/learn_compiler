# Research: sources/linux/include/linux/ktime.h

## Purpose
This header defines nanosecond-resolution `ktime_t` arithmetic and conversion helpers used throughout kernel timekeeping.

## Important APIs/Data Structures
Helpers include `ktime_set()`, add/sub macros, nanosecond/microsecond/millisecond add/sub variants, `timespec64_to_ktime()`, `ktime_to_timespec64()`, `ktime_to_ns()`, comparisons, `ktime_after()`, `ktime_before()`, `ktime_divns()`, unit conversions, `ktime_add_safe()`, conditional timespec conversion, and `ns_to_ktime()`/`us_to_ktime()`/`ms_to_ktime()`.

## Control Flow
Callers construct `ktime_t` values from seconds/nanoseconds or raw units, perform signed arithmetic, compare values, divide by units for conversions, and convert to/from `timespec64` when interacting with APIs using structured time.

## Dependencies
It depends on bug checks, jiffies/time constants, Linux integer types, `ktime_t` definition from included time types, and `__ktime_divns()` for division cases that need helper support.

## Integration Points
It integrates timer, scheduler, tracing, device, and timekeeping code that needs compact signed nanosecond timestamps.

## Risks
Plain add/sub can overflow; `ktime_add_safe()` exists for saturation-safe addition. Unit conversion must avoid signed/unsigned surprises. Division paths differ by architecture word size.

## Test/Build Signals
Tests should cover construction normalization, negative values, comparisons, add/sub overflow boundaries, unit conversions, division, timespec round trips, and 32-bit versus 64-bit builds.
