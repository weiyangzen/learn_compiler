# Research: sources/linux/include/linux/time64.h

## Purpose
Defines 64-bit kernel time types, timespec/itimerspec structures, validation helpers, arithmetic, and nanosecond conversions.

## Important APIs/Data Structures
`time64_t`, `timeu64_t`, `struct timespec64`, and `struct itimerspec64` are the central types. Constants define time and ktime bounds. Helpers compare, test epoch, add/subtract normalized timespecs, validate regular/settimeofday/strict times, convert to nanoseconds, add nanoseconds inline, and safely add with overflow saturation.

## Control Flow
Callers validate incoming times, normalize arithmetic through `set_normalized_timespec64()`, convert to scalar nanoseconds for `ktime_t`, and saturate conversions at ktime bounds.

## Dependencies
The header depends on math64 helpers, VDSO time64 definitions, and UAPI time constants.

## Integration Points
Timekeeping, hrtimers, syscalls, filesystem timestamps, VDSO code, and compatibility conversions use `timespec64` as the common safe representation.

## Risks
`timespec64_valid()` rejects dates before 1970, while internal monotonic deltas may need different validation. `timespec64_add_ns()` must remain always-inline for VDSO usage. Overflow handling differs between raw conversion and safe addition.

## Test/Build Signals
Unit tests should cover normalization, negative seconds, nanosecond overflow, `KTIME_MAX/MIN` saturation, settimeofday limits, and VDSO compile constraints.
