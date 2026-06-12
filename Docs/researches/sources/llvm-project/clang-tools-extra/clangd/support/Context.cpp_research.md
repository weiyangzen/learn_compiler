# Research: sources/llvm-project/clang-tools-extra/clangd/support/Context.cpp

## Purpose

Implements the lightweight immutable context object used to carry request-scoped clangd data through synchronous and asynchronous code.

## Important APIs and Data Structures

`Context::empty()`, `Context::clone()`, `Context::current()`, and `Context::swapCurrent()` are implemented around shared `Data` chains and a thread-local current context.

## Control Flow

The current context starts empty per thread. `swapCurrent()` exchanges it with a replacement and returns the previous value; `clone()` shares the immutable data chain.

## Dependencies

Depends on `Context.h`, assertions, shared pointers, and thread-local storage.

## Integration Points

Integrated by logging, tracing, cancellation, and async runners that need implicit request-scoped state.

## Risks

The API relies on explicit context restoration by RAII helpers; forgetting to restore can leak request state within a thread.

## Test and Build Signals

Signals are unit tests for derivation, lookup, clone behavior, and thread-local isolation.
