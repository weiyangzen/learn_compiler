# Research: sources/llvm-project/clang-tools-extra/clangd/support/Cancellation.h

## Purpose

Declares cooperative cancellation support and the LLVM error type used when clangd work is cancelled.

## Important APIs and Data Structures

Exports `Canceler`, `cancelableTask()`, `isCancelled()`, and `CancelledError` with `Reason`, `log()`, and `convertToErrorCode()`.

## Control Flow

Callers create a cancelable context, run work under it, invoke the canceler from another control path, and either poll `isCancelled()` or return `CancelledError`.

## Dependencies

Depends on clangd `Context`, LLVM `ErrorInfo`, `raw_ostream`, and standard function/error-code facilities.

## Integration Points

Used by request scheduling, async tasks, and APIs that need to map cancellation into LLVM's error model.

## Risks

The API does not enforce polling frequency or reason semantics, so cancellation latency and error interpretation depend on caller discipline.

## Test and Build Signals

Signals are compile coverage for cancellation users and tests consuming `CancelledError` as an LLVM `Error`.
