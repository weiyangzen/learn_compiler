# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.tuple/format.functions.tests.h

## Purpose
Provides the shared conformance matrix for C++23 pair and tuple formatter behavior.

## Important APIs and Data Structures
Defines `enum class color` and a `std::formatter<color, CharT>` specialization for named color strings. Helpers cover `pair<int,int>`, pair/string combinations, one-, two-, and three-element tuples, nested pair/tuple combinations, escaping of chars and strings, `m` and `n` type options, width/alignment, and cv/ref-qualified tuple element types.

## Control Flow
`run_tests` orchestrates all pair, tuple, nested, escaping, and reference-qualified cases. It passes expected output and expected exceptions to caller-supplied callbacks so the same matrix can run under `std::format` and `std::vformat`.

## Dependencies
Uses `<format>`, `<tuple>`, `<utility>`, and libc++ helpers such as `format.functions.common.h`, `make_string.h`, `test_format_string.h`, `test_format_context.h`, `assert_macros.h`, `concat_macros.h`, and `test_macros.h`.

## Integration Points
These files validate libc++'s C++23 `std::formatter` specialization for `std::pair` and `std::tuple`. They integrate tuple-like element formatting, string/debug escaping of nested strings and chars, pair map-style `m` formatting, separator/bracket mutators, and both compile-time and runtime format-string paths.

## Risks
Tuple formatting has several sharp edges: one-element tuple punctuation, pair-only `m` type constraints, nested tuple escaping, reference-qualified element types, and exact invalid-spec diagnostics. The `std::format` drivers intentionally cannot test most invalid runtime strings after P2216, so the `vformat` and `.verify.cpp` files are important complements.

## Test and Build Signals
The tests are C++23-only with `GCC-ALWAYS_INLINE-FIXME`; some drivers XFAIL on missing floating-point `to_chars`. Passing signals include exact output checks, `std::format_error` validation, expected compile-time diagnostics in `.verify.cpp`, and `static_assert(test())` in parse/setter basics.
