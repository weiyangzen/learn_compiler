# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/value_or.mandates.verify.cpp

## Purpose
This negative compile test verifies mandates for `std::expected<T, E>::value_or`. It confirms the `const&` overload requires a copy-constructible value type and convertible fallback, while the `&&` overload requires a move-constructible value type and convertible fallback.

## Important APIs/data structures
The test uses `std::expected`, `std::in_place`, `std::move`, and local fixtures `NonCopyable`, `NonMovable`, and `NotConvertibleFromInt`. These fixtures isolate the exact failing trait in each scenario.

## Control flow
Inside `test()`, four blocks call `value_or(5)` on either const lvalues or rvalues. Each call instantiates a distinct invalid path and is annotated with the expected static assertion.

## Dependencies
It includes `<expected>` and `<utility>`. It is a C++23 verify test and passes `-Xclang -verify-ignore-unexpected=error` to keep the diagnostic matching focused.

## Integration points
The file tests the public fallback-value observer against libc++'s internal mandate checks. It complements `expected<void, E>::error_or` mandate coverage, which applies the same pattern to error values.

## Risks
The comments use diagnostic regexes, but wording changes to static assertions still require updates. The test assumes that direct construction of the local fixtures selects the intended overloads.

## Test/build signals
Passing signal is verify-mode compilation with all expected notes and errors. Trait regressions show up as missing static assertions for copy, move, or convertibility requirements.
