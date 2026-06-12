# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime/time.zone.zonedtime.members/assign.local_time.pass.cpp

## Purpose
validates the `std::chrono::zoned_time` member operation `assign local_time` and its observable chrono result. Source comments/directives identify: `UNSUPPORTED: c++03, c++11, c++14, c++17` `UNSUPPORTED: no-filesystem, no-localization, no-tzdb` `XFAIL: libcpp-has-no-experimental-tzdb` `XFAIL: availability-tzdb-missing` `<chrono>`.

## Important APIs/Data Structures
The important surface in this file is `time_zone`, `zoned_time`, `local_time`, `sys_time`, `sys_seconds`, `local_seconds`, `seconds`, `weeks`, `years`, `duration`, `sys_time_point`, `local_time_point`, and 1 more. Local declarations include helper functions `test_unique`, `test_nonexistent`, `test_ambiguous`, helper types none, and aliases `duration`, `sys_time_point`, `local_time_point`, `zoned_time`, `__tp_`. These are used as conformance probes rather than production implementation entry points.

## Control Flow
helper functions `test_unique`, `test_nonexistent`, `test_ambiguous` set up focused scenarios before `main` calls them; `main` executes assertion blocks and returns zero on success; 59 runtime/assert macro checks validate observable values.

## Dependencies
standard/library includes: `<cassert>`, `<chrono>`, `<concepts>`, `<type_traits>`, `"test_macros.h"` test support headers: `test_macros.h` lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`

## Integration Points
This file integrates with `libc++ chrono tzdb conformance suite`, `tzdb lookup/default-zone plumbing`, `IANA zone database data used by lit runtime tests`. It contributes one narrow conformance signal to the surrounding libc++ test hierarchy at `sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.zonedtime/time.zone.zonedtime.members`.

## Risks
Member regressions usually affect conversion direction, stored-zone identity, duration normalization, or accidental recomputation of local/sys time with the wrong offset.

## Test/Build Signals
lit gating: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: no-filesystem, no-localization, no-tzdb`; `XFAIL: libcpp-has-no-experimental-tzdb`; `XFAIL: availability-tzdb-missing`; runtime `.pass.cpp` executable with assertions; 0 `static_assert` checks and 59 runtime/assert-macro checks detected in the source.
