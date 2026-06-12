# Research: sources/llvm-project/libcxx/test/libcxx/time/time.clock/time.clock.gps/time.clock.gps.members/assert.from_utc.pass.cpp

## Purpose
Checks hardening assertions for `gps_clock::from_utc` when adding the UTC-to-GPS offset would overflow.

## Important APIs/Data Structures
`std::chrono::gps_clock::from_utc`, `utc_time`, `gps_time`, duration aliases from nanoseconds through years, and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
For nanoseconds, microseconds, milliseconds, and seconds, the test calls the last safe input then the first overflowing input. It also statically and dynamically validates larger-than-seconds duration conversions that cannot overflow after common-type normalization.

## Dependencies
Includes `<chrono>` and `check_assertion.h`. Requires C++20 chrono clocks, unix assertion support, tzdb-enabled configuration, and extensive/debug hardening.

## Integration Points
Protects libc++'s overflow checks in chrono clock conversion code for GPS time.

## Risks
The expected failure string is libc++-specific. The offset constant must match implementation semantics for GPS conversion.

## Test/Build Signals
Requires `std-at-least-c++20`, hardening mode `extensive` or `debug`, and unix headers. Passing means boundary-safe conversions run and overflowing ones trip the expected assertion.
