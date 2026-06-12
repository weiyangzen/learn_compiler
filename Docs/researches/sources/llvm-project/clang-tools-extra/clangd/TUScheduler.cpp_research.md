# Research: sources/llvm-project/clang-tools-extra/clangd/TUScheduler.cpp

## Purpose

`TUScheduler.cpp` implements clangd's per-translation-unit scheduling engine. It manages active files, asynchronous AST workers, preamble workers, request queues, debounce/skipping of obsolete updates, diagnostics publication, preamble reuse, AST caching, worker status reporting, and memory profiling.

The design separates preamble builds from main-file AST work so reads can use cached or stale preambles while updates eventually rebuild a compatible preamble and publish diagnostics.

## Important APIs/Data Structures

- `TUScheduler`: public scheduler implementation for file `update()`, `remove()`, generic `run()`, `runQuick()`, `runWithAST()`, `runWithPreamble()`, `blockUntilIdle()`, `fileStats()`, cached-AST listing, and `profile()`.
- `ASTWorker`: per-open-file worker that serializes updates and AST reads, owns current `ParseInputs`, schedules preamble updates, builds diagnostics ASTs, and manages cancellation/invalidation.
- `PreambleThread`: per-file preamble builder that keeps only the latest pending preamble request except forced diagnostic cases.
- `ASTCache`: shared LRU cache of idle `ParsedAST` objects keyed by `ASTWorker *`.
- `HeaderIncluderCache`: maps headers to reliable open main-file proxies that include them, allowing headers to borrow compile commands.
- `SynchronizedTUStatus`: threadsafe status state with callback emission.
- `PreambleThrottlerRequest`: RAII acquisition/release of throttled preamble-build resources.
- `ASTWorkerHandle`: lifetime handle that stops workers on destruction.
- `DebouncePolicy`: computes update debounce durations from recent AST rebuild times.
- Metrics: preamble filesystem latency ratio, preamble build size, serialized size, AST access counters in local functions.

## Control Flow

`TUScheduler::update()` creates an `ASTWorker` for a newly tracked file or reuses an existing one, records whether contents changed, updates last active file, and enqueues an update task. `ASTWorker::update()` obtains a compile command, optionally borrows a reliable proxy command for headers, invalidates cached AST state when inputs changed, builds a compiler invocation, sends a preamble request to `PreambleThread`, and may emit diagnostics using an existing/stale preamble while waiting for the preamble pipeline to catch up.

`PreambleThread::run()` waits for the latest request, optionally queues on `PreambleThrottler`, builds or reuses a preamble, reports preamble metrics, updates the header includer cache for reliable commands, and calls back into `ASTWorker::updatePreamble()`. That callback stores the new preamble atomically on the AST worker queue, invalidates old cached ASTs, notifies preamble waiters, and generates diagnostics if requested.

`ASTWorker::run()` serializes normal requests and preamble-result requests. It calls `scheduleLocked()` to prioritize preamble updates, run reads immediately, debounce auto-diagnostic updates, downgrade cancelled updates, and skip dead updates. Content-changing updates invalidate queued reads whose invalidation policy allows it. Work runs under a semaphore to cap active expensive tasks and under the file-specific context provider.

`runWithAST()` enqueues a read that takes a cached AST if available or rebuilds one from current inputs and the latest preamble, runs the caller action, and returns the AST to the LRU cache. `runWithPreamble()` runs preamble-only reads on the preamble task runner and can wait for the first preamble when stale consistency is allowed.

Shutdown clears file data, which destroys worker handles, stops workers, prevents further result publication, stops preamble threads, wakes waiters, and waits for task runners.

## Dependencies

The implementation depends on clangd compile commands, compiler invocation construction, config, diagnostics, global compilation database, parsed ASTs, preambles, include-cleaner records, cancellation/context, logging, memory profiling, path support, crash reporting, threading, tracing, Clang frontend/compiler APIs, and LLVM concurrency/string/error utilities.

## Integration Points

- `ClangdServer` uses `TUScheduler` as the core async parse/read engine.
- `GlobalCompilationDatabase` supplies compile commands and fallback commands.
- `ParsingCallbacks` receive preamble ASTs, main AST diagnostics, failed AST diagnostics, preamble publication, and file status updates.
- `PreambleThrottler` can limit concurrent preamble builds across workers.
- `HeaderIncluderCache` connects preamble include graphs to future header compile-command selection.
- `ContextProvider` injects request/file config into scheduled work.
- `MemoryTree` profiling reports retained preamble, AST, and header-includer cache memory.

## Risks

- Concurrency is intricate: worker queues, preamble queues, condition variables, semaphores, cancellation contexts, and publication locks must stay ordered to avoid races or deadlocks.
- Diagnostics may be generated from stale preambles for responsiveness, so code must preserve eventual consistency and avoid publishing backwards results.
- Dead-update skipping and debounce logic can suppress work; incorrect liveness rules could drop diagnostics or serve wrong AST versions.
- Header compile-command borrowing depends on reliable commands and stable proxy choices; stale associations are intentionally tolerated to avoid expensive header preamble invalidations.
- AST cache ownership moves between workers and the shared LRU; misuse can destroy ASTs under locks or double-cache entries.
- `blockUntilIdle()` assumes no concurrent normal scheduling and has to wait through AST worker, preamble worker, and resulting preamble callbacks.
- Crash reporting may include source only when an environment variable is set, so default crash dumps may omit useful content.

## Test/Build Signals

Tests should cover new-file worker creation, document removal, compile command fallback and header proxy borrowing, preamble reuse vs rebuild, forced rebuilds, diagnostics modes (`Yes`, `No`, `Auto`), stale preamble reads, cancellation invalidation on content updates, dead update skipping, debounce timing, AST cache eviction/reuse, `blockUntilIdle()`, status rendering, throttled preamble builds, synchronous mode, and memory profiling.

Build failures often indicate drift in `TUScheduler.h`, `Preamble`/`ParsedAST` APIs, thread support, cancellation/context APIs, or `ParsingCallbacks` signatures.
