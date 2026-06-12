# Research: sources/llvm-project/libcxx/test/libcxx/time/time.clock/time.clock.gps/time.clock.gps.members/assert.to_utc.pass.cpp

## Purpose
Checks hardening assertions for `gps_clock::to_utc` when subtracting the GPS-to-UTC offset would underflow.

## Important APIs/Data Structures
`std::chrono::gps_clock::to_utc`, `gps_time`, `utc_time`, duration aliases, and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
The test exercises the lowest safe input and one tick below it for nanosecond, microsecond, millisecond, and second clocks. It then proves day/week/month/year representations cannot underflow and calls them at runtime.

## Dependencies
Includes `<chrono>` and `check_assertion.h`; depends on libc++ chrono/tzdb feature availability and hardening assertions.

## Integration Points
Covers defensive arithmetic in GPS-to-UTC conversion, parallel to the `from_utc` overflow test.

## Risks
Boundary constants and assertion text are implementation-specific. Calendar-duration behavior depends on common-type conversion to seconds.

## Test/Build Signals
Lit requires C++20, unix headers, and extensive/debug hardening; tzdb-missing configurations are XFAILed. Failure indicates missing or wrong underflow protection.
