# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/MissingStdForwardCheck.h

## Purpose
Declares the C++11 check for forwarding reference parameters that are not passed to `std::forward` or a configured equivalent.

## Important APIs/data structures
Stores `ForwardFunction`, gates on C++11, overrides option storage, matcher registration, diagnostics, and source-spelled traversal.

## Control flow
Construction reads the fully qualified forward function name used by the implementation matcher.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and module registration.

## Risks
`ForwardFunction` is a `StringRef` option value, so lifetime and exact qualification matter.

## Test/build signals
Tests should verify option round-trip and traversal behavior.

## Additional scope note
The configurable `ForwardFunction` lets projects replace `std::forward` with an equivalent wrapper while keeping the same forwarding-reference detection machinery.
