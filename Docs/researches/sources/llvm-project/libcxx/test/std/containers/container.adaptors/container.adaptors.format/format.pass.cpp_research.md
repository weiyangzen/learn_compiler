# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/container.adaptors.format/format.pass.cpp

## Purpose
Validates the primary `std::formatter` specializations for container adaptors and the exact formatted shape of stack, queue, and priority queue values.

## Important APIs/Data Structures
- Source size: 77 lines.
- Exercised API surface: `format`, `iterator`
- `std::formatter` and format/vformat contexts for adaptor formatting
- Local declarations/concepts: `Arg`, `CharT`, `FormatContext`, `FormatCtxT`, `OutIt`, `String`, `StringViewT`, `T`, `charT`, `formatter`

## Control Flow
The driver builds representative stack/queue adaptor values, passes them to shared formatting helpers, and checks formatted output or parse exceptions from `main`.
Observed helpers/entry points: `main`, `test`, `test_fmt`, `test_format`. Assertion profile: 1 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <array>, <cassert>, <concepts>, <format>, <queue>, <stack>
- Local libc++ test helpers: test_format_context.h, test_macros.h, make_string.h
- Lit/test-suite directives: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME

## Integration Points
Feeds libc++ C++23 container-adaptor formatting conformance; failures point to `<format>` parser/formatter integration for `stack`, `queue`, and `priority_queue` rather than application code.

## Risks
- Formatter regressions often appear in nested range specs, escaping rules, dynamic argument indexing, locale flags, or exact exception diagnostics.
- Compile-time formatter constraints can silently widen or narrow accepted adaptor/value combinations.

## Test/Build Signals
- Expected signal is a `.pass.cpp` test that compiles, runs, and exits with all assertions satisfied.
- Lit directives constrain execution: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME
