# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.info/time.zone.info.sys/ostream.pass.cpp

## Purpose
Tests libc++'s chosen stream formatting for `std::chrono::sys_info`.

## Important APIs/Data Structures
`operator<<` for `sys_info`, `basic_stringstream`, chrono `sys_seconds`, `sys_days`, offsets, saves, and abbreviations.

## Control Flow
Templated tests stream min/max and normal-range `sys_info` values, comparing exact output for `char` and optional `wchar_t`.

## Dependencies
Includes chrono, memory, sstream, assertion macros, `test_macros.h`, `make_string.h`, and `concat_macros.h`.

## Integration Points
Covers displayed timezone interval information used by local_info formatting and diagnostics.

## Risks
Output format is unspecified by the standard and libc++-specific. Locale and floating-point formatting availability can affect execution.

## Test/Build Signals
Requires C++20 and localization, with XFAILs for missing fp-to-chars or experimental tzdb. Passing means exact stream output remains stable.
