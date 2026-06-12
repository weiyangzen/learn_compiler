# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/or_else.mandates.verify.cpp

## Purpose
This negative compile test checks mandate diagnostics for `std::expected<T, E>::or_else` when `T` is non-void. It verifies that callbacks must return a specialization of `std::expected` with the same `value_type` as the receiver.

## Important APIs/data structures
The file exercises `std::expected<int, int>::or_else` on `&`, `const&`, `&&`, and `const&&` receivers. Local functions return either plain `int` or `std::expected<NotSameAsInt, int>` to trigger the two mandate failures.

## Control flow
The `test()` function is organized by ref-qualified overload. Each block constructs an error-state `std::expected<int, int>` and calls `or_else` with a deliberately invalid callback while `expected-error` and `expected-note` comments describe required diagnostics.

## Dependencies
It includes `<expected>` and `<utility>`. It requires the Clang verify harness used by libc++ `.verify.cpp` tests and is unsupported before C++23.

## Integration points
The test binds public monadic API constraints to libc++'s internal static assertions and diagnostic wording. It overlaps conceptually with the void `or_else` mandate test but uses `std::expected<int, int>`.

## Risks
Diagnostic text and secondary template errors can change as implementation details evolve. The test permits some regex matching but still depends on stable static assertion messages and instantiation paths.

## Test/build signals
Passing signal is a verify-mode compile where all expected errors and notes are produced. A missing or extra diagnostic means the `or_else` mandate enforcement or diagnostic surface changed.
