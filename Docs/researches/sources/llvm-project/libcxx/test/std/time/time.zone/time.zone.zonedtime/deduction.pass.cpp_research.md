# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime/deduction.pass.cpp

## Purpose
checks class template argument deduction guides for `std::chrono::zoned_time` across default, sys-time, local-time, name, pointer, and converting zoned-time constructors. Source comments/directives identify: `UNSUPPORTED: c++03, c++11, c++14, c++17` `UNSUPPORTED: no-filesystem, no-localization, no-tzdb` `XFAIL: libcpp-has-no-experimental-tzdb` `XFAIL: availability-tzdb-missing` `<chrono>`.

## Important APIs/Data Structures
The important surface in this file is `time_zone`, `zoned_time`, `local_time`, `sys_time`, `choose`, `seconds`. Local declarations include helper functions none, helper types none, and aliases none. These are used as conformance probes rather than production implementation entry points.

## Control Flow
`main` executes assertion blocks and returns zero on success; 29 compile-time assertions guard overload constraints and type properties.

## Dependencies
standard/library includes: `<chrono>`, `<concepts>`, `<string>`, `"test_offset_time_zone.h"` test support headers: `test_offset_time_zone.h` lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`

## Integration Points
This file integrates with `libc++ chrono tzdb conformance suite`, `tzdb lookup/default-zone plumbing`, `custom `offset_time_zone` test traits`. It contributes one narrow conformance signal to the surrounding libc++ test hierarchy at `sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime`.

## Risks
Deduction guide regressions can silently change the `zoned_time<Duration, TimeZonePtr>` specialization selected by user code, especially for string-like names versus custom pointer-like zone objects.

## Test/Build Signals
lit gating: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`; runtime `.pass.cpp` executable with assertions; 29 `static_assert` checks and 0 runtime/assert-macro checks detected in the source.
