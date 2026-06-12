# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.tuple/format.functions.format.verify.cpp

## Purpose
Compile-fail coverage for invalid `std::format` format specs on tuple and pair formatter specializations.

## Important APIs and Data Structures
Uses `std::format` with `std::make_tuple` and `std::make_pair` inputs plus expected-error and expected-note annotations for invalid specs such as `{::}`, `{::^}`, `{:+}`, and invalid `{:m}` arity.

## Control Flow
The file has no runtime flow; the libc++ verify harness compiles it expecting consteval format-string checking to fail at each annotated call, including wide variants when enabled.

## Dependencies
Uses `<format>`, `<tuple>`, `<utility>`, and libc++ helpers such as `format.functions.common.h`, `make_string.h`, `test_format_string.h`, `test_format_context.h`, `assert_macros.h`, `concat_macros.h`, and `test_macros.h`.

## Integration Points
These files validate libc++'s C++23 `std::formatter` specialization for `std::pair` and `std::tuple`. They integrate tuple-like element formatting, string/debug escaping of nested strings and chars, pair map-style `m` formatting, separator/bracket mutators, and both compile-time and runtime format-string paths.

## Risks
Tuple formatting has several sharp edges: one-element tuple punctuation, pair-only `m` type constraints, nested tuple escaping, reference-qualified element types, and exact invalid-spec diagnostics. The `std::format` drivers intentionally cannot test most invalid runtime strings after P2216, so the `vformat` and `.verify.cpp` files are important complements.

## Test and Build Signals
The tests are C++23-only with `GCC-ALWAYS_INLINE-FIXME`; some drivers XFAIL on missing floating-point `to_chars`. Passing signals include exact output checks, `std::format_error` validation, expected compile-time diagnostics in `.verify.cpp`, and `static_assert(test())` in parse/setter basics.
