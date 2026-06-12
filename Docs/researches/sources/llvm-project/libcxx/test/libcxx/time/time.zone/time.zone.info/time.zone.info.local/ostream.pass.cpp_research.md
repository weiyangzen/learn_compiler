# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.info/time.zone.info.local/ostream.pass.cpp

## Purpose
Tests libc++'s chosen stream formatting for `std::chrono::local_info`.

## Important APIs/Data Structures
`operator<<` for `local_info`, `sys_info`, `basic_stringstream`, `MAKE_STRING_VIEW`, and chrono calendar/duration types.

## Control Flow
Templated tests stream `local_info` for unique, nonexistent, ambiguous, and unspecified result codes, comparing exact output for `char` and, when available, `wchar_t`.

## Dependencies
Includes chrono, memory, sstream, assertion macros, `test_macros.h`, `make_string.h`, and `concat_macros.h`.

## Integration Points
Covers user-visible diagnostics/formatting for local timezone lookup results.

## Risks
The standard leaves the format unspecified, so this is a libc++ stability test. It is sensitive to floating-point `to_chars` availability and localization support.

## Test/Build Signals
Unsupported before C++20 and without localization; XFAILs missing fp-to-chars or experimental tzdb. Passing means exact formatting for narrow and wide streams is stable.
