# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/error_or.mandates.verify.cpp

## Purpose
Verifies C++23 `std::expected::error_or` mandate diagnostics for copy/move constructibility and convertibility of the error type.

## Important APIs/Data Structures
`std::expected`, `error_or`, `std::unexpect`, `std::move`, and custom `NonCopyable`, `NonMovable`, and `NotConvertibleFromInt` types.

## Control Flow
The `const&` overload is tested with a non-copyable error type and a default argument not convertible to the error type. The `&&` overload is tested with a non-movable error type and a non-convertible argument. Each invalid use expects static assertion diagnostics.

## Dependencies
Includes `<expected>` and `<utility>`; unsupported before C++23.

## Integration Points
Covers constraints for fallback error extraction from `expected`.

## Risks
Invalid-code tests are sensitive to compiler diagnostics and secondary template errors.

## Test/Build Signals
Passing means mandate checks reject unsuitable `error_or` instantiations with expected messages.
