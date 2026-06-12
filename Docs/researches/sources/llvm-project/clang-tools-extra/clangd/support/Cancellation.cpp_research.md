# Research: sources/llvm-project/clang-tools-extra/clangd/support/Cancellation.cpp

## Purpose

Implements context-based cancellation state for clangd tasks.

## Important APIs and Data Structures

`CancelState`, `StateKey`, `cancelableTask()`, `Canceler`, and `isCancelled()` are the main APIs.

## Control Flow

`cancelableTask()` creates shared atomic cancellation state, derives it into a new `Context`, and returns a callable that stores a reason code. `isCancelled()` retrieves the state from a context and returns the current reason or zero.

## Dependencies

Depends on clangd `Context`, `<atomic>`, shared pointers, and the declarations in `Cancellation.h`.

## Integration Points

Integrated with request/task execution paths that propagate `Context::current()` across async work.

## Risks

Cancellation is cooperative; tasks must poll. Reason values are integer conventions, and overwriting/cross-thread visibility relies on the shared atomic.

## Test and Build Signals

Signals are unit tests for context propagation, canceler invocation, default non-cancelled state, and cancellation-aware operations returning `CancelledError`.
