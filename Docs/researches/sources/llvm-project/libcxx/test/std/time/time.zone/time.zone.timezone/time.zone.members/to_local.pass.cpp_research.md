# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.timezone/time.zone.members/to_local.pass.cpp

## Purpose
Tests `std::chrono::time_zone::to_local(sys_time<Duration>) const`.

## Important APIs/Data Structures
Uses a fixed-offset zone `Etc/GMT+1`, `locate_zone`, `sys_time<Duration>`, `local_time<Duration>`, and chrono duration types from nanoseconds through years.

## Control Flow
`main` locates `Etc/GMT+1`, then asserts `to_local` subtracts one hour from sys times expressed as nanoseconds, microseconds, seconds, days, weeks, months, and years.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono, format, cassert, string_view, and libc++ test diagnostics.

## Integration Points
Tests the direct conversion path used by `zoned_time` and formatters when converting sys-time instants to local-time values.

## Risks
`Etc/GMT+1` has the POSIX-style reversed sign convention, so expected values subtract one hour. Month/year duration arithmetic can be surprising and depends on chrono duration semantics.

## Test/Build Signals
Passing confirms `to_local` preserves duration granularity while applying the zone offset correctly.
