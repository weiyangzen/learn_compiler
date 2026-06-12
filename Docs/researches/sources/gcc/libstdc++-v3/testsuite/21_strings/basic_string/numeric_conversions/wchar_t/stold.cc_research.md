# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/numeric_conversions/wchar_t/stold.cc

## Purpose
Runtime coverage for `stold`, checking valid conversions, partial parses via index outputs, and exception behaviour on invalid or out-of-range input.

## Important APIs/Data Structures
- String-based numeric conversion entry points from `<string>`
- Exception types `std::invalid_argument` and `std::out_of_range`, plus index-output parameters where relevant
- Boundary values sourced from `std::numeric_limits`

## Control Flow
- The main test function alternates successful conversions with exception-expected blocks, updating output index parameters and validating boundary behaviour with `numeric_limits` values.

## Dependencies
- `<testsuite_hooks.h>` for `VERIFY` and the libstdc++ testsuite harness
- DejaGnu directives embedded in comments control language mode, target requirements, or expected diagnostics/assembly scans

## Integration Points
- Connects `<string>` conversion helpers to lower-level parsing/formatting facilities such as `strto*`, `wcsto*`, `snprintf`, `std::format`, locale, and `errno` handling.

## Risks
- Numeric conversion behaviour varies with language mode, feature-test macro level, and sometimes locale/CRT formatting quirks, so these tests encode several conditional expectations.
- Long-double cases already acknowledge some platform-specific breakage through dg-xfail directives.

## Test/Build Signals
- DejaGnu mode/target signals: dg-do run { target c++11; dg-require-string-conversions ""; dg-xfail-run-if "broken long double IO" { newlib_broken_long_double_io
- Runtime assertions: 8 `VERIFY` checks in the source file
- Successful execution without triggering `VERIFY(false)` or unexpected exceptions is the primary runtime signal
