# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/numeric_conversions/wchar_t/to_wstring.cc

## Purpose
Baseline runtime coverage for `to_wstring` across integer and floating-point overload families.

## Important APIs/Data Structures
- String-based numeric conversion entry points from `<string>`
- Reference output generation via `snprintf` or `std::format`, depending on language mode and feature macros

## Control Flow
- The test enumerates a representative set of overloads and compares the produced strings against canonical literals or suffixes for each numeric category.

## Dependencies
- `<testsuite_hooks.h>` for `VERIFY` and the libstdc++ testsuite harness
- DejaGnu directives embedded in comments control language mode, target requirements, or expected diagnostics/assembly scans

## Integration Points
- Connects `<string>` conversion helpers to lower-level parsing/formatting facilities such as `strto*`, `wcsto*`, `snprintf`, `std::format`, locale, and `errno` handling.

## Risks
- Numeric conversion behaviour varies with language mode, feature-test macro level, and sometimes locale/CRT formatting quirks, so these tests encode several conditional expectations.
- Long-double cases already acknowledge some platform-specific breakage through dg-xfail directives.

## Test/Build Signals
- DejaGnu mode/target signals: dg-do run { target c++11; dg-require-string-conversions ""
- Runtime assertions: 6 `VERIFY` checks in the source file
- Successful execution without triggering `VERIFY(false)` or unexpected exceptions is the primary runtime signal
