# Research: sources/llvm-project/clang-tools-extra/clangd/support/ThreadCrashReporter.cpp

## Purpose

Implements per-thread crash handler chaining for clangd diagnostics.

## Important APIs and Data Structures

`CurrentReporter`, `ThreadCrashReporter::runCrashHandlers()`, constructor/destructor behavior, and atomic signal fences are important.

## Control Flow

A reporter installs itself as the current thread-local reporter, links to the previous one, and `runCrashHandlers()` walks the thread-local chain to run registered callbacks during crash reporting.

## Dependencies

Depends on `ThreadCrashReporter.h`, atomics, thread-local storage, and LLVM function utilities through the header.

## Integration Points

Integrated with crash diagnostics so worker threads can expose context such as current task or file.

## Risks

Crash handlers must be signal/crash-safe enough for their environment; thread-local chaining only reports the crashing thread's registered context.

## Test and Build Signals

Signals are tests or crash harnesses confirming nested reporters run in order and restore previous reporters on destruction.
