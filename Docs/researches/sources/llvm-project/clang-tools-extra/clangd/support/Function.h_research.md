# Research: sources/llvm-project/clang-tools-extra/clangd/support/Function.h

## Purpose

Provides clangd utility wrappers for asynchronous callbacks and synchronous event broadcasting.

## Important APIs and Data Structures

`Callback<T>` aliases `llvm::unique_function<void(llvm::Expected<T>)>`. `Event<T>`, `Event<T>::Listener`, and move-only `Event<T>::Subscription` implement listener registration, automatic unsubscription, and scoped observation.

## Control Flow

Callers register listeners with `observe()`, which stores a listener/id pair under a recursive mutex and returns a subscription. Destroying or move-assigning a subscription removes the listener. `broadcast()` synchronously invokes all current listeners while holding the listener mutex.

## Dependencies

Depends on LLVM `FunctionExtras`, LLVM `Expected`, mutexes, tuples, utility helpers, and standard function/vector facilities.

## Integration Points

Used by clangd server-style APIs that return results through callbacks and by components that need scoped event listeners.

## Risks

Broadcast is synchronous and non-reentrant by convention, so slow listeners block other listeners and recursive broadcasts can deadlock or behave unexpectedly. `Event` destruction asserts all subscriptions have been released.

## Test and Build Signals

Signals are successful builds of callback/event users and unit tests covering move-only callbacks, subscription move/destruction, broadcast delivery, and listener cleanup.
