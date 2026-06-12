# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/CancellationTests.cpp

## Purpose
This file tests clangd's cooperative cancellation support built on `Context`. It verifies cancellation handles, nested cancellation reasons, lifetime behavior, and cancellation propagation across threads.

## Important APIs/data structures
Key APIs are `cancelableTask`, `Canceler`, `Context`, `WithContext`, `isCancelled`, and `Notification`. The local `NestedTasks` struct creates outer and inner cancelable contexts with distinct integer reasons.

## Control flow
Tests create a cancelable task, install its `Context` with `WithContext`, call the returned canceler, and assert the visible cancellation state. Nested tests build an inner task while the outer context is current, then cancel either inner or outer handles to check inheritance. The asynchronous test moves a context into a worker thread, cancels from the parent thread, releases a `Notification`, and checks the worker observed cancellation.

## Dependencies
It depends on `support/Cancellation.h`, `support/Context.h`, `support/Threading.h`, C++ atomics/threads/optionals, and gtest/gmock.

## Integration points
These tests protect cancellation semantics used by clangd background tasks, request handlers, and async utilities. They ensure cancellation state is context-bound rather than tied to stack lifetime of the canceler or task handle.

## Risks
Incorrect ownership can make cancellation disappear too early, leak into unrelated contexts, or fail across threads. Nested contexts are especially risky because outer cancellation should dominate inherited child contexts while child cancellation should not affect the parent.

## Test/build signals
The clangd unit-test binary runs these tests. Passing signals that cancellation handles remain safe across object lifetimes and that context propagation works in synchronous and threaded paths.
