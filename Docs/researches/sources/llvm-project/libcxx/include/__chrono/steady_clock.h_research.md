# Research: sources/llvm-project/libcxx/include/__chrono/steady_clock.h

## Purpose

Declares libc++'s monotonic `chrono::steady_clock` when the platform has monotonic clock support.

## Important APIs and Data Structures

Defines exported class `steady_clock` with `nanoseconds` duration, nested `rep`, `period`, `time_point`, `is_steady = true`, and static exported `now()`.

## Control Flow

The class is present only under `_LIBCPP_HAS_MONOTONIC_CLOCK`; `now()` is implemented out of line by the library/platform layer.

## Dependencies

Depends on duration, time_point, config, and ABI annotations.

## Integration Points

Used by public `<chrono>`, high_resolution_clock alias selection, timed waits, and user timing code.

## Risks

Platform monotonic behavior and ABI export of `now()` are critical. Misconfigured availability changes public type availability and high_resolution_clock identity.

## Test/Build Signals

Build tests should cover monotonic and non-monotonic configurations. Runtime tests should verify `now()` is monotonic enough for steady clock expectations and has the declared duration/time_point types.
