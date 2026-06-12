# Research: sources/linux/drivers/md/dm-vdo/time-utils.h

## Purpose
`time-utils.h` provides simple inline wrappers for converting kernel time values and reading current monotonic or realtime clocks in nanoseconds or microseconds.

## Important APIs/Data Structures
The APIs are `ktime_to_seconds(ktime_t reltime)`, `current_time_ns(clockid_t clock)`, and `current_time_us()`. They use `ktime_t`, `clockid_t`, and kernel constants `NSEC_PER_SEC` and `NSEC_PER_USEC`.

## Control Flow
`ktime_to_seconds()` divides a relative nanosecond time by seconds-per-nanosecond scale. `current_time_ns()` returns `ktime_get_ns()` for `CLOCK_MONOTONIC` and `ktime_get_real_ns()` for all other clocks. `current_time_us()` reads realtime nanoseconds and divides to microseconds.

## Dependencies
The header includes Linux `ktime`, `time`, and base type headers.

## Integration Points
Timing and statistics code can include this header to avoid open-coding clock selection and unit conversion. The UDS-style include guard name suggests the helper may be shared with code migrated from UDS.

## Risks
`current_time_ns()` treats every non-monotonic `clockid_t` as realtime, so callers needing other clock domains cannot use it as a general clock multiplexer. Integer division truncates fractional seconds or microseconds.

## Test/Build Signals
Tests should validate monotonic versus realtime branch selection with fakes where possible, and conversion truncation behavior. Build signals come from kernel time API availability.
