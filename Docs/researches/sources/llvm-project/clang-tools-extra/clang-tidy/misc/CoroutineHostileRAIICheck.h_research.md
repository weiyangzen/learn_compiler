# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/CoroutineHostileRAIICheck.h

## Purpose
Declares the coroutine RAII lifetime check, which detects hostile RAII objects persisting across coroutine suspension points.

## Important APIs/Data Structures
`CoroutineHostileRAIICheck` derives from `ClangTidyCheck`, supports C++20 only, overrides matcher registration, option storage, diagnostics, and traversal kind. Private state consists of vectors for denied RAII type names and allowed awaitable/callee names.

## Control Flow
The header establishes that implementation will run with `TK_AsIs` traversal and C++20 gating, then report matches during `check`.

## Dependencies
Includes clang-tidy base, AST type traits, AST match finder, LLVM `StringRef`, and `std::vector`.

## Integration Points
The implementation consumes the vectors from parsed clang-tidy options. The module registers this class under the misc check namespace.

## Risks
The public interface relies on string-list configuration and exact AST traversal behavior. Changing traversal kind could alter which suspension expressions and RAII declarations are visible.

## Test/Build Signals
Build should validate coroutine AST type availability under the chosen Clang configuration. Tests need C++20 mode and option round-trip coverage.
