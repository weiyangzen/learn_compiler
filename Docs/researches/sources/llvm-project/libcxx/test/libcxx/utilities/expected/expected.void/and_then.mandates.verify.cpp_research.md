# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.void/and_then.mandates.verify.cpp

## Purpose
This negative compile test verifies mandates for `std::expected<void, E>::and_then`. It ensures callbacks return a `std::expected` specialization and that the returned expected has the same `error_type` as the receiver.

## Important APIs/data structures
The file exercises `std::expected<void, int>::and_then` across all ref-qualified overloads. Local callbacks either return plain `int` or `std::expected<int, NotSameAsInt>` to violate each mandate.

## Control flow
The `test()` function is divided into `&`, `const&`, `&&`, and `const&&` sections. Each section calls `and_then` on a value-state expected and relies on verify comments to match the resulting template diagnostics.

## Dependencies
It includes `<expected>` and `<utility>`. It is a C++23 verify test.

## Integration points
The test covers the void-value specialization of expected's monadic chaining API. It pairs with non-void monadic mandate tests but differs because the callback takes no value argument.

## Risks
Secondary diagnostics from trying to use a non-expected return type may shift with implementation details. The intended risk is accepting invalid callback results or mismatched error channels.

## Test/build signals
Passing signal is verify-mode compilation with all annotated static assertion diagnostics. A missing same-error-type error would indicate incorrect monadic type propagation.
