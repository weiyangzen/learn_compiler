# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.void/error_or.mandates.verify.cpp

## Purpose
This negative compile test verifies mandates for `std::expected<void, E>::error_or`. It checks copy and move constructibility of the error type and convertibility of the fallback argument to the error type.

## Important APIs/data structures
The test uses `std::expected<void, E>`, `std::unexpect`, `std::move`, and local fixtures `NonCopyable`, `NonMovable`, and `NotConvertibleFromInt`.

## Control flow
The `test()` function contains four invalid calls: const lvalue with noncopyable error, const lvalue with nonconvertible fallback, rvalue with nonmovable error, and rvalue with nonconvertible fallback. Each call is annotated with expected static assertion and follow-on diagnostics.

## Dependencies
It includes `<expected>` and `<utility>`. It is unsupported before C++23 and uses verify-mode diagnostic expectations.

## Integration points
The file covers the void-specialized counterpart to non-void `value_or` mandate checking. It protects error fallback behavior used by code that consumes expected failures.

## Risks
Some expected diagnostics are secondary conversion or deleted-constructor errors, so they can vary with implementation mechanics. The semantic risk is allowing `error_or` to instantiate for unusable error or fallback types.

## Test/build signals
Passing signal is verify-mode compilation with all expected errors. Missing copy, move, or convertibility diagnostics indicate a mandate enforcement regression.
