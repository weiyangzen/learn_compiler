# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/transform_error.mandates.verify.cpp

## Purpose
This negative compile test validates mandate enforcement for `std::expected<T, E>::transform_error` with non-void `T`. It ensures the transformed error type is a valid `std::unexpected` argument and can be constructed from the callback result.

## Important APIs/data structures
The test uses `std::expected<int, int>::transform_error`, `std::unexpected<int>`, `std::move`, and callback templates returning invalid categories: `std::unexpected<int>` and `int&`. A global `int val` backs the reference-returning callback.

## Control flow
The `test()` function covers `&`, `const&`, `&&`, and `const&&` overloads. Each call intentionally instantiates `transform_error` with an invalid result type and annotates the diagnostics expected from static assertions and constructor failures.

## Dependencies
It includes `<expected>` and `<utility>`. It relies on Clang verify comments and is unsupported before C++23.

## Integration points
The file probes the link between `transform_error` result-type deduction and the `[expected.un.general]` restrictions used by `std::unexpected`. It provides coverage for non-void `expected`, paired with a similar void-specialization test.

## Risks
Several diagnostics are secondary effects of invalid template instantiations, including union reference-member errors. Refactoring the implementation could alter those secondary messages while preserving the intended mandate.

## Test/build signals
Passing signal is successful verify-mode compilation with the listed errors. Missing static assertion diagnostics indicate weakened mandate checks; unexpected diagnostics indicate noisier or changed template failure behavior.
