# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/value.observers.verify.cpp

## Purpose
This negative compile test checks mandates on `std::expected<T, E>::value()` observer overloads for non-void `T`. It verifies that throwing `bad_expected_access<E>` remains well-formed only when the error type supports the required copy and move construction.

## Important APIs/data structures
The file uses `std::expected<int, E>::value`, `std::move`, and `MoveOnly.h`. Local fixtures distinguish copy-constructible, copy-only, and copy-plus-move error types.

## Control flow
The `test()` function groups calls by ref-qualified overload: `&`, `const&`, `&&`, and `const&&`. Valid cases compile, while invalid cases include `expected-error` annotations for static assertions and, when exceptions are enabled, deleted constructor calls.

## Dependencies
It includes `<expected>`, `<utility>`, and `MoveOnly.h`. The test is C++23-or-newer and depends on verify diagnostics, with conditional diagnostic expectations under `_LIBCPP_HAS_EXCEPTIONS`.

## Integration points
The test targets the public `value()` observer but also checks the construction requirements for `bad_expected_access<E>` that are reached when no value is present. It documents libc++'s static assertion messages for these mandates.

## Risks
Diagnostic multiplicity varies with exception support and static assertion behavior, as acknowledged by the comments. Changes in `bad_expected_access` construction internals can affect expected secondary diagnostics.

## Test/build signals
Passing signal is verify-mode compilation with all annotated errors. Compile success without errors would mean mandate enforcement is missing; extra errors would suggest changed implementation diagnostics.
