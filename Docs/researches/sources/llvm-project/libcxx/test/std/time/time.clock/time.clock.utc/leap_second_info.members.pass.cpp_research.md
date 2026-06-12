# Research: sources/llvm-project/libcxx/test/std/time/time.clock/time.clock.utc/leap_second_info.members.pass.cpp

## Purpose
This libc++ conformance test validates `std::chrono::utc_clock` leap_second_info.members conformance against the C++ chrono specification.

## Important APIs/Data Structures
Primary APIs/data structures are `leap_second_info`, `seconds`. Local aliases/helpers are no local aliases beyond direct standard-library names.

## Control Flow
The file uses compile-time assertions to instantiate the target API and verify its type/value contract.

## Dependencies
Direct includes are `<chrono>`, `<type_traits>`. Libc++ test support dependencies are no libc++ test helper headers.

## Integration Points
Integrated through the C++20 time-zone-enabled clock tests for `utc_clock`; it depends on tzdb/leap-second support and interoperates with `utc_clock`, `sys_time`, and formatted chrono output.

## Risks
The main risk is off-by-one behavior at leap-second boundaries, wrong epoch offsets, or duration common-type loss when converting between clocks.

## Test/Build Signals
lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`; expected result is successful compile and execution; 1 `static_assert` checks; 0 runtime/test-macro assertions; 37 source lines.
