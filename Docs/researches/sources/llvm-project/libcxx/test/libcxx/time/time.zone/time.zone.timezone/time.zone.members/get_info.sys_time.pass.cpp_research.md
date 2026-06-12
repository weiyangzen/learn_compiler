# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.timezone/time.zone.members/get_info.sys_time.pass.cpp

## Purpose
Tests `time_zone::get_info(sys_time)` behavior not covered by public tests, especially corrupt final continuations and FORMAT field processing.

## Important APIs/Data Structures
`tzdb::locate_zone`, `time_zone::get_info`, `sys_info::abbrev`, fake tzdata, `std::format`, and runtime exception helpers.

## Control Flow
The test loads controlled zones, checks a zone whose last continuation incorrectly has an UNTIL, validates errors for invalid FORMAT fields, then checks `%z` abbreviation expansion for several offsets and save values.

## Dependencies
Uses chrono, fstream, algorithm, format, filesystem helpers, assertion/concat macros, and `test_tzdb.h`.

## Integration Points
Exercises the public `get_info` API through implementation-specific database shapes and abbreviation formatting.

## Risks
Exception message matching and FORMAT grammar are libc++-specific. Some checks are skipped when exceptions are disabled.

## Test/Build Signals
Requires C++20 and tzdb. Passing means invalid database shapes are detected and `%z` abbreviations format as expected.
