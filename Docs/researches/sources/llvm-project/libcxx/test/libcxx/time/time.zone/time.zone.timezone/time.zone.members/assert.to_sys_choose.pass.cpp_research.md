# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.timezone/time.zone.members/assert.to_sys_choose.pass.cpp

## Purpose
Checks hardening assertions for `time_zone::to_sys(local_time, choose)` at clock boundaries.

## Important APIs/Data Structures
`time_zone::to_sys` with `std::chrono::choose`, `locate_zone`, `local_seconds`, and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
The test calls the `choose::earliest` overload near the minimum and `choose::latest` near the maximum using fixed-offset zones so only arithmetic bounds matter.

## Dependencies
Includes `<chrono>` and `check_assertion.h`; requires C++20, tzdb, unix headers, and hardening.

## Integration Points
Complements the non-choose `to_sys` assertion test and covers the disambiguating overload.

## Risks
Tied to exact diagnostics and fixed IANA zone availability. It avoids real transition ambiguity by design.

## Test/Build Signals
Passing confirms boundary protection exists in the overload that accepts a `choose` policy.
