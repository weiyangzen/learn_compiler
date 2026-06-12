# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.void/value.lwg3940.verify.cpp

## Purpose
This negative compile test checks LWG3940-related mandates for `std::expected<void, E>::value()`. It verifies that lvalue `value()` requires copy-constructible `E`, and rvalue `value()` also requires move-constructible `E`.

## Important APIs/data structures
The file uses `std::expected<void, E>`, `std::unexpect`, `std::move`, `MoveOnly.h`, and a local `CopyOnly` fixture. The fixtures trigger missing copy and missing move construction separately.

## Control flow
The `test()` function first constructs an error-state expected with a move-only error and calls both lvalue and rvalue `value()`. It then repeats with a copy-only error to isolate the rvalue move requirement.

## Dependencies
It includes `<expected>` and `MoveOnly.h`. It requires C++23, RTTI, and exceptions, because the invalid path constructs `bad_expected_access<E>`.

## Integration points
The file specifically documents the corrected standard wording from LWG3940 for `expected<void, E>::value`. It connects observer mandates with exception object construction requirements.

## Risks
The expected diagnostics include both static assertions and deleted constructor calls. Changes to exception construction internals can alter secondary diagnostics while still preserving the mandate.

## Test/build signals
Passing signal is verify-mode compilation with errors for non-copyable and non-movable error types. If the rvalue call accepts a copy-only error, the LWG3940 move requirement is not enforced.
