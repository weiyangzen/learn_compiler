# Research: sources/gcc/libstdc++-v3/testsuite/std/format/string.cc

## Purpose
Validates the core format-string parser for `{fmt}` grammar, width/precision rules, indexing modes, and two parser bug regressions.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::vformat`.

## Control Flow
`main()` drives the scenario by calling `test_no_args()`, `test_indexing()`, `test_format_spec()`, `test_pr110862()`, `test_pr110974()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<format>`, `<testsuite_hooks.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Feature-test macro checks are brittle by design: any macro value skew immediately breaks compilation or preprocessing. Parser tests depend on specific failure categories and, in a few places, substrings in exception messages, so diagnostics can drift independently of functionality.

## Test/Build Signals
- `dg-do run` in C++20 mode.
- `VERIFY` count: 92; `static_assert` count: 0.
- Feature-test/build macros touched: `__cpp_lib_format_ranges`.
- Regression tags present: PR libstdc++/110862 out-of-bounds read on invalid format string; PR libstdc++/110974 out of bounds read on invalid format string "{:{}.".
