# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/numeric_conversions/char/errno.cc

## Purpose
Regression test ensuring successful `stoi` does not clobber a pre-existing `errno` value.

## Important APIs/Data Structures
- String-based numeric conversion entry points from `<string>`
- Exception types `std::invalid_argument` and `std::out_of_range`, plus index-output parameters where relevant
- Process-global `errno` as an observable side effect

## Control Flow
- The test seeds `errno`, performs a successful conversion, and then checks that the prior value was preserved.

## Dependencies
- `<testsuite_hooks.h>` for `VERIFY` and the libstdc++ testsuite harness
- DejaGnu directives embedded in comments control language mode, target requirements, or expected diagnostics/assembly scans

## Integration Points
- Connects `<string>` conversion helpers to lower-level parsing/formatting facilities such as `strto*`, `wcsto*`, `snprintf`, `std::format`, locale, and `errno` handling.

## Risks
- Numeric conversion behaviour varies with language mode, feature-test macro level, and sometimes locale/CRT formatting quirks, so these tests encode several conditional expectations.

## Test/Build Signals
- DejaGnu mode/target signals: dg-do run { target c++11; dg-require-string-conversions ""
- Runtime assertions: 1 `VERIFY` checks in the source file
- Successful execution without triggering `VERIFY(false)` or unexpected exceptions is the primary runtime signal
