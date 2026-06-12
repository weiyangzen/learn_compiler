# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.void/or_else.mandates.verify.cpp

## Purpose
This negative compile test verifies mandates for `std::expected<void, E>::or_else`. It ensures callbacks return a `std::expected` specialization and that the returned expected's `value_type` remains `void`.

## Important APIs/data structures
The test uses `std::expected<void, int>::or_else`, `std::unexpected<int>`, and `std::move`. Local callbacks either return `int` or `std::expected<NotSameAsInt, int>` to trigger invalid result and invalid value-type diagnostics.

## Control flow
The `test()` function covers `&`, `const&`, `&&`, and `const&&` overloads. Each overload has one call for a non-expected return and one call for an expected return with the wrong value type.

## Dependencies
It includes `<expected>` and `<utility>`. It is a C++23 verify test.

## Integration points
The file tests the void-value specialization of the `or_else` monadic recovery API. It is parallel to the non-void `or_else` mandate test but has fewer secondary constructor diagnostics.

## Risks
The static assertion messages and template instantiation notes are part of the expected output. Implementation refactors can change secondary diagnostics around non-expected return types.

## Test/build signals
Passing signal is verify-mode compilation with all expected errors. If a callback returning non-void expected is accepted, the value-type preservation mandate is broken.
