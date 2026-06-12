# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/FunctionTests.cpp

## Purpose
This file tests the `Event<T>` helper from `support/Function.h`. It focuses on subscription lifetime, move assignment of subscriptions, and broadcast delivery counts.

## Important APIs/data structures
The important API is `Event<int>` with `observe`, `broadcast`, and RAII `Event<int>::Subscription` handles.

## Control flow
The test starts with no subscribers and broadcasts once. It then adds a subscriber, broadcasts, adds a second subscriber, broadcasts again, move-assigns one subscription from another, and exits the scope to destroy all subscriptions. Counter assertions after each broadcast prove which callbacks are active.

## Dependencies
It depends on `support/Function.h`, gtest, and gmock.

## Integration points
`Event` is a small observer primitive used where clangd needs scoped callbacks without manual deregistration. This test documents that subscription ownership controls callback lifetime.

## Risks
Subscription move semantics are easy to get wrong: duplicate active subscriptions or missed unsubscription would produce extra callbacks or dangling callbacks after observer objects die.

## Test/build signals
Passing indicates broadcasts only reach currently live subscriptions and that moving subscription handles transfers ownership cleanly.
