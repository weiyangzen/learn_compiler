# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.timezone/time.zone.members/get_info.sys_time.pass.cpp

## Purpose
Validates `std::chrono::time_zone::get_info(sys_time<Duration>) const` over fixed zones, duration types, common DST transitions, rule interpretation edge cases, and known historical bug cases.

## Important APIs/Data Structures
Defines `to_sys_seconds`, `assert_equal(sys_info, sys_info)`, string-formatting `assert_equal`, `assert_range`, and `assert_cycle`. Uses `time_zone`, `sys_info`, `locate_zone`, `std::format`, and chrono calendar types.

## Control Flow
`main` runs basic tests for GMT, duration overloads, Antarctica/Syowa, Asia/Hong_Kong, Europe/Berlin, and America/St_Johns. It then runs targeted rule tests for standard/universal transition times and alternative abbreviations, followed by bug-derived fixtures for African, American, Argentinian, and European zones.

## Dependencies
The file is currently unsupported for C++03 through C++26 and requires filesystem, localization, and tzdb when enabled. It XFAILs missing experimental tzdb and availability. Includes chrono, algorithm, cassert, format, and libc++ diagnostics.

## Integration Points
This is the main public conformance stress test for sys-time timezone interval lookup, feeding the behavior of `to_local`, `zoned_time`, and local transition calculations.

## Risks
Fixture expectations are tied to IANA tzdb history and can change as database facts are corrected. The lit C++-mode unsupported line currently disables the test across known modes, so it may function as staged or future coverage.

## Test/Build Signals
When enabled, passing signals correct interval begin/end, offset, save, and abbreviation computation across many rule forms and historical edge cases.
