# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.timezone/time.zone.members/sys_info.zdump.pass.cpp

## Purpose
Cross-validates libc++ `time_zone::get_info(sys_time)` output against the external `zdump` tool for every loaded time zone.

## Important APIs/Data Structures
Defines a local `sys_info` wrapper containing a zone name and a `std::formatter<sys_info, char>` specialization that emits `zdump -V`-like lines. Uses `process` to walk intervals from year 1800 to 2100 on 64-bit `time_t`, or to 2037 otherwise.

## Control Flow
`main` creates a temporary `zdump.txt`, iterates all `tzdb.zones`, streams libc++-generated transition lines, invokes `zdump -V -c<first>,<last> <zone>`, reads the output, and requires exact string equality.

## Dependencies
Requires C++20, filesystem, localization, tzdb, `long_tests`, and an available `zdump`; unsupported when `has-no-zdump`. Includes chrono, format, fstream, cassert, filesystem test helper, and diagnostics.

## Integration Points
Provides end-to-end validation of libc++'s tzdb parser/rule engine against the platform reference tool.

## Risks
Highly environment-sensitive: `zdump` version, installed tzdb version, `time_t` width, and formatting conventions must align with libc++ input data. It is expensive and gated as a long test.

## Test/Build Signals
Passing signals full-zone transition parity with `zdump` over the configured year range.
