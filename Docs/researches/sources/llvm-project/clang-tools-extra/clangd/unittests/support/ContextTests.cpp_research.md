# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/ContextTests.cpp

## Purpose
This file tests clangd's typed immutable `Context` mechanism. It verifies basic key/value lookup, move-only values, and parent/child derivation behavior.

## Important APIs/data structures
The central types are `Context` and template `Key<T>`. Tests use `Context::empty()`, `derive`, `get`, and `std::unique_ptr<int>` as a move-only stored value.

## Control flow
`Simple` derives two integer values and reads both back. `MoveOps` stores a `unique_ptr`, moves the context, and verifies the value remains accessible. `Builders` creates a parent context, derives a child that overrides one key and adds another, and asserts parent and child lookups behave independently.

## Dependencies
It depends only on `support/Context.h`, gtest, and standard library move semantics via `std::unique_ptr`.

## Integration points
`Context` underpins request-scoped state throughout clangd, including cancellation, tracing, configuration, and other contextual services. These tests protect the assumptions that derived contexts can shadow keys without mutating parents.

## Risks
Broken move or derivation semantics could corrupt request-local state, lose move-only payloads, or cause child values to leak into parent contexts. Such failures would be subtle because many higher-level systems use `Context` implicitly.

## Test/build signals
Passing clangd unit tests here signal that basic context storage and lookup remain stable for scalar and move-only values.
