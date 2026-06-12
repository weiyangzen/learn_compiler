# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.info/time.zone.info.local/ostream.pass.cpp

## Purpose
Tests `operator<<` for `std::chrono::local_info`.

## Important APIs/Data Structures
Builds a `local_info` from two zeroed `sys_info` objects and streams it into `std::basic_ostringstream<CharT>`.

## Control Flow
Template `test<CharT>()` streams the value and asserts the returned stream reference is the same object. `main` runs `char` and optionally `wchar_t`.

## Dependencies
Requires C++20 and localization. It XFAILs when floating-point `to_chars` or experimental tzdb support is unavailable. Includes `<chrono>`, `<sstream>`, `<memory>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Confirms the stream insertion overload exists for both narrow and wide streams and obeys normal stream-return conventions.

## Risks
The Standard leaves the output format unspecified, so this public test intentionally does not check text. A private libc++ test covers exact formatting.

## Test/Build Signals
Passing confirms streamability and correct return reference for `local_info`.
