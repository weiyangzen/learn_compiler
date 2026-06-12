# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.timezone/time.zone.members/assert.to_local.pass.cpp

## Purpose
Checks hardening assertions for `time_zone::to_local` when fixed offsets would move system times outside local clock limits.

## Important APIs/Data Structures
`std::chrono::locate_zone`, `time_zone::to_local`, `sys_seconds::min/max`, and assertion helpers.

## Control Flow
The test uses fixed-offset zones `Etc/GMT+1` and `Etc/GMT-1` to avoid database transition variability, then calls conversions expected to underflow or overflow local time.

## Dependencies
Includes `<chrono>` and `check_assertion.h`; requires C++20, tzdb, unix headers, and hardening.

## Integration Points
Covers boundary checks in timezone conversion from system time to local time.

## Risks
Depends on availability and semantics of fixed IANA zones. Exact assertion strings are libc++-specific.

## Test/Build Signals
Passing means impossible boundary conversions assert in extensive/debug hardening modes.
