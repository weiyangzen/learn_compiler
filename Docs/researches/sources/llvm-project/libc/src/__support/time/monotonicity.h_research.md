# Research: sources/llvm-project/libc/src/__support/time/monotonicity.h

## Purpose
Converts realtime absolute timeouts to monotonic absolute timeouts to avoid wall-clock jumps affecting timed waits.

## Important APIs/Data Structures
The main API is `internal::ensure_monotonicity(AbsTimeout &timeout)`.

## Control Flow
If the timeout is realtime, it converts the timestamp from `CLOCK_REALTIME` to `CLOCK_MONOTONIC`, rebuilds an `AbsTimeout` marked non-realtime, clamps before-epoch conversions to `{0, 0}`, and asserts the result is valid.

## Dependencies
Depends on time macros, assertions, `AbsTimeout`, and `clock_conversion`.

## Integration Points
Used conditionally by raw mutexes, raw rwlocks, and condition variables when `LIBC_COPT_TIMEOUT_ENSURE_MONOTONICITY` is enabled.

## Risks
Conversion ignores `clock_gettime` errors through `convert_clock`. The conversion is approximate and captures the offset at call time only.

## Test/Build Signals
Tests should cover realtime-to-monotonic conversion, already-monotonic no-op behavior, before-epoch clamping, and timed waits under adjusted realtime clocks where possible.
