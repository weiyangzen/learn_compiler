# Research: sources/gcc/libstdc++-v3/testsuite/util/slow_clock.h

## Purpose
Defines a synthetic clock that advances at one-third the rate of `std::chrono::system_clock`, allowing timeout-related tests to detect code that returns too early.

## Important APIs/Data Structures
- `__gnu_test::slow_clock` provides the standard clock typedefs `rep`, `period`, `duration`, `time_point`, and `is_steady`.
- `now()` reads `system_clock::now()` and returns a time point with the epoch duration divided by three.

## Control Flow
- Each call to `now()` samples real system time and scales the duration before returning it.
- There is no persisted state.

## Dependencies
- `<chrono>`.

## Integration Points
- Suitable anywhere a clock type parameter is accepted, especially timeout and wait-related tests in the testsuite.
- Mimics the `Clock` named requirement closely enough to drop into chrono-based templates.

## Risks
- Because it is not steady and is derived from `system_clock`, system time adjustments still affect it.
- Code under test must be written generically over a clock type to take advantage of this helper.

## Test/Build Signals
- Header-only utility with no direct assertions.
- Runtime validation comes from timeout tests behaving differently under `slow_clock` than under `system_clock`.
