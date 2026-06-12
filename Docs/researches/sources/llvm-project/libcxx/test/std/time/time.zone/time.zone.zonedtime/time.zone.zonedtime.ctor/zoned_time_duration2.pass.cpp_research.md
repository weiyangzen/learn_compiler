# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime/time.zone.zonedtime.ctor/zoned_time_duration2.pass.cpp

## Purpose
validates the `std::chrono::zoned_time` constructor form represented by `zoned_time_duration2`, including resulting zone selection and stored time. Source comments/directives identify: `UNSUPPORTED: c++03, c++11, c++14, c++17` `UNSUPPORTED: no-filesystem, no-localization, no-tzdb` `XFAIL: libcpp-has-no-experimental-tzdb` `XFAIL: availability-tzdb-missing` `<chrono>`.

## Important APIs/Data Structures
The important surface in this file is `time_zone`, `zoned_time`, `sys_time`, `seconds`, `duration`, `time_point`, `duration2`, `time_point2`. Local declarations include helper functions none, helper types none, and aliases `duration`, `time_point`, `duration2`, `time_point2`. These are used as conformance probes rather than production implementation entry points.

## Control Flow
`main` executes assertion blocks and returns zero on success; 6 compile-time assertions guard overload constraints and type properties; 3 runtime/assert macro checks validate observable values.

## Dependencies
standard/library includes: `<chrono>`, `<concepts>`, `<cassert>` lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`

## Integration Points
This file integrates with `libc++ chrono tzdb conformance suite`. It contributes one narrow conformance signal to the surrounding libc++ test hierarchy at `sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime/time.zone.zonedtime.ctor`.

## Risks
Constructor regressions can appear as wrong default-zone lookup, accepting invalid `TimeZonePtr` traits, losing duration precision through `common_type_t`, or choosing the wrong side of an ambiguous local time.

## Test/Build Signals
lit gating: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`; runtime `.pass.cpp` executable with assertions; 6 `static_assert` checks and 3 runtime/assert-macro checks detected in the source.
