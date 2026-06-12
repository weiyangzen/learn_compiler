# Research: sources/gcc/libstdc++-v3/testsuite/std/format/ranges/feature_test.cc

## Purpose
Preprocessor-only check that `<format>` exposes `__cpp_lib_format_ranges` with the expected C++23 value.

## Important APIs/Data Structures

## Control Flow
The file is preprocess-only and relies on top-level declarations, static assertions, and `dg-` directives instead of a runtime `main()`.

## Dependencies
- Headers: `<format>`.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Feature-test macro checks are brittle by design: any macro value skew immediately breaks compilation or preprocessing.

## Test/Build Signals
- `dg-do preprocess` in C++23 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
- Feature-test/build macros touched: `__cpp_lib_format_ranges`.
