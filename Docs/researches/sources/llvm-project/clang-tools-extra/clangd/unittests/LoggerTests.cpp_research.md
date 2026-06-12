# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/LoggerTests.cpp

## Purpose
This file tests clangd's `error()` helper overloads from `support/Logger.h`. It verifies formatted messages, optional error-code conversion, safe lifetime capture of formatted arguments, and consumption of nested errors.

## Important APIs/Data Structures
- `error("...")` creates an `llvm::Error` with an inconvertible error code.
- `error(errc, "...")` creates an `llvm::Error` convertible to the supplied `std::error_code`.
- `llvm::toString()`, `llvm::errorToErrorCode()`, and `handleAllErrors()` inspect and consume errors.
- `std::optional<llvm::Error>` stores a delayed error in the lifetime test.

## Control Flow
`Overloads` checks plain and formatted errors both with and without explicit error codes. `Lifetimes` formats a `StringRef` to a local string, mutates the original string, and verifies the error retained the original value. `ConsumeError` embeds one `llvm::Error` inside another formatted error and checks the inner error was consumed safely.

## Dependencies
The test depends on `support/Logger.h`, LLVM error utilities, `llvm/Support/Errc.h`, gtest/gmock, and `std::optional`.

## Integration Points
These helpers are used throughout clangd for diagnostics and error propagation. The tests ensure logs and errors are safe to format from temporary or soon-mutated values.

## Risks
- The tests focus on message construction and error-code conversion, not logging sinks or verbosity behavior.
- `ConsumeError` relies on formatting semantics that consume moved `llvm::Error` values; future format changes must preserve checked-error safety.

## Test/Build Signals
Passing tests signal that clangd's error formatting overloads preserve message text, error-code behavior, and LLVM checked-error invariants.
