# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/container.adaptors.format/format.functions.format.pass.cpp

## Purpose
Exercises `std::format` for stack and queue formatter support using compile-time checked format strings and the shared adaptor-formatting cases.

## Important APIs/Data Structures
- Source size: 62 lines.
- Exercised API surface: `format`
- `std::formatter` and format/vformat contexts for adaptor formatting
- Local declarations/concepts: `CharT`, `T`, `charT`, `formatter`

## Control Flow
The driver builds representative stack/queue adaptor values, passes them to shared formatting helpers, and checks formatted output or parse exceptions from `main`.
Observed helpers/entry points: `main`. Assertion profile: 0 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <format>, <cassert>
- Local libc++ test helpers: format.functions.tests.h, test_format_string.h, test_macros.h, assert_macros.h, concat_macros.h
- Lit/test-suite directives: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: availability-fp_to_chars-missing; XFAIL: LLVM-LIBC-FIXME

## Integration Points
Feeds libc++ C++23 container-adaptor formatting conformance; failures point to `<format>` parser/formatter integration for `stack`, `queue`, and `priority_queue` rather than application code.

## Risks
- Formatter regressions often appear in nested range specs, escaping rules, dynamic argument indexing, locale flags, or exact exception diagnostics.
- Compile-time formatter constraints can silently widen or narrow accepted adaptor/value combinations.

## Test/Build Signals
- Expected signal is a `.pass.cpp` test that compiles, runs, and exits with all assertions satisfied.
- Lit directives constrain execution: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: availability-fp_to_chars-missing; XFAIL: LLVM-LIBC-FIXME
