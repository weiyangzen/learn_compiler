# Research: sources/gcc/libstdc++-v3/testsuite/20_util/time_point/comparison_operators/three_way.cc

## Purpose
Checks C++20 three-way comparison support for `std::chrono::time_point`.

## Important APIs/data structures
- `std::chrono::system_clock::now`.
- `std::chrono::time_point_cast<seconds>`.
- `operator<=>` and helper `std::is_lt`.

## Control flow
- `test01()` captures a nanosecond-resolution system time point and another value rounded to seconds after adding two seconds.
- It first asserts the two time points are unequal, then checks `ns <=> s` produces an ordering classified as less-than.
- `main()` runs `test01()`.

## Dependencies
- Public headers: `<chrono>`, `<testsuite_hooks.h>`.
- C++20 comparison support.

## Integration points
- Expands chrono comparison coverage into spaceship-operator territory added in newer standards.
- Combines `now()` with `time_point_cast` so ordering is tested across different duration granularities.

## Risks
- The test depends on truncation behavior of `time_point_cast<seconds>` plus a two-second offset; the chosen values make the ordering robust, but the mixed precision intent is subtle.
- Only the less-than case is checked.

## Test/build signals
- `// { dg-do run { target c++20 } }`.
- `VERIFY` checks expose runtime comparison regressions or incorrect common-type ordering.
