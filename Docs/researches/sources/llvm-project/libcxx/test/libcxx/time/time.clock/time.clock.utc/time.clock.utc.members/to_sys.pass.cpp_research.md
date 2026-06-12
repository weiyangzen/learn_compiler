# Research: sources/llvm-project/libcxx/test/libcxx/time/time.clock/time.clock.utc/time.clock.utc.members/to_sys.pass.cpp

## Purpose
Tests `utc_clock::to_sys` conversion around positive and negative leap-second transitions.

## Important APIs/Data Structures
`std::chrono::utc_clock::to_sys`, `utc_time`, `sys_time`, `sys_days`, fake tzdb files, and `TEST_REQUIRE` diagnostics.

## Control Flow
After loading synthetic leap data, the test builds UTC instants from system instants plus elapsed leap seconds. For positive transitions it verifies clamping through the inserted second; for negative transitions it verifies the system clock jumps ahead.

## Dependencies
Uses chrono, fstream, filesystem test helpers, assertion helpers, concatenation helpers, and `test_tzdb.h`.

## Integration Points
Covers the UTC-to-system direction and leap-second edge handling that public chrono conversions rely on.

## Risks
Boundary behavior differs by result resolution, so the test explicitly checks nanosecond points and zero-duration aliases. It is tied to synthetic tzdb setup.

## Test/Build Signals
Unsupported before C++20 and without tzdb dependencies. Passing confirms correct clamping and offset behavior around leap transitions.
