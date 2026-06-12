# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.info/time.zone.info.sys/ostream.pass.cpp

## Purpose
Tests `operator<<` for `std::chrono::sys_info`.

## Important APIs/Data Structures
Creates a zeroed `sys_info` and streams it to `std::basic_ostringstream<CharT>`, checking only the returned stream reference.

## Control Flow
Template `test<CharT>()` constructs the value, streams it, and compares addresses. `main` runs for `char` and conditionally `wchar_t`.

## Dependencies
Requires C++20 and localization. It XFAILs missing floating-point `to_chars` and experimental tzdb support. Includes `<chrono>`, `<sstream>`, `<memory>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Guards stream insertion availability for the data returned by `time_zone::get_info(sys_time)`.

## Risks
No exact output is asserted because the Standard specifies an unspecified format. Availability of locale/format internals can still affect build support.

## Test/Build Signals
Passing confirms the overload compiles and returns `os`.
