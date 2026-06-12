# Research: sources/llvm-project/clang-tools-extra/clangd/support/ThreadCrashReporter.h

## Purpose

Declares an RAII helper for registering thread-local crash reporting callbacks.

## Important APIs and Data Structures

`ThreadCrashReporter`, `runCrashHandlers()`, constructor accepting callback(s), and disabled copying are the key APIs.

## Control Flow

Callers create reporter objects around work; crash handling invokes the static runner to execute callbacks registered on the current thread.

## Dependencies

Depends on LLVM `FunctionExtras` for move-only callable storage.

## Integration Points

Used by thread/task infrastructure and code that wants richer crash dumps.

## Risks

Reporter lifetime must cover the work being diagnosed, and callbacks must avoid unsafe operations during crash handling.

## Test and Build Signals

Signals are compile coverage plus tests for nested reporters and callback execution.
