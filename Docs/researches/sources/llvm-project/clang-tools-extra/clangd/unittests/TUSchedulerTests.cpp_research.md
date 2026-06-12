# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TUSchedulerTests.cpp

## Purpose
This file tests clangd's translation-unit scheduler. It validates update sequencing, diagnostics publication, cancellation, debounce behavior, preamble/AST lifecycle, cache eviction, missing files/headers, compile-command errors and warnings, status reporting, includer caching, active-file preservation, and preamble throttling.

## Important APIs/Data Structures
Key APIs include `TUScheduler`, `TUScheduler::Options`, `WantDiagnostics`, `ASTAction`, `PreambleData`, `ParsedAST`, `ParseInputs`, `MockFS`, `MockCompilationDatabase`, `Notification`, and `TUStatus`. Local helpers include `TUSchedulerTests`, `optsForTest`, path-binding context helpers, `TUState` matcher, and diagnostics callbacks.

## Control Flow
The fixture creates an in-memory filesystem and compilation database, opens or updates files through the scheduler, schedules operations, and waits for asynchronous diagnostics or callbacks. Tests vary scheduler options such as debounce, async preamble building, retention policy, worker threads, and throttling, then assert observed callbacks, diagnostics, statuses, and cache behavior.

## Dependencies
It depends on clangd scheduler, server, compiler, diagnostics, preamble, parsed-AST, config, include-cleaner, cancellation/context/threading/tracing support, `TestFS.h`, `TestIndex.h`, LLVM concurrency/string utilities, and gtest/gmock.

## Integration Points
The scheduler is central to clangd's live-file model, so these tests integrate virtual filesystem updates, compile command lookup, preamble rebuilds, AST work queues, diagnostics delivery, cancellation tokens, and status telemetry. They also protect behavior expected by the LSP server when users edit files rapidly.

## Risks
The file is concurrency-heavy and can be sensitive to timing, notification ordering, debounce intervals, and thread scheduling. Tests involving cancellation, stale preambles, cache eviction, and throttling can become flaky if synchronization contracts are weakened or if implementation work moves between scheduler threads.

## Test/Build Signals
Positive runtime signals are all `TUSchedulerTests.*` cases and `DebouncePolicy.Compute` passing without hangs. Strong signals include deterministic diagnostic counts, expected status transitions, no crashes on invalidation, and stable behavior under many rapid updates.
