# Research: sources/llvm-project/clang-tools-extra/clangd/index/BackgroundQueue.cpp

## Purpose
`BackgroundQueue.cpp` implements the priority work queue used by clangd's background indexer. It handles worker blocking, priority ordering, duplicate suppression, priority boosts, progress notification, idle waiting, and shutdown.

## Important APIs/data structures
The file implements `BackgroundQueue::preventThreadStarvationInTests`, `work`, `stop`, `adjust`, `push`, `append`, `boost`, `blockUntilIdleForTest`, and `notifyProgress`. A file-local atomic `PreventStarvation` disables low thread priority in tests. Queue state includes a heap vector, stats, condition variable, boost map, seen task keys, and optional progress callback declared in `Background.h`.

## Control flow
Workers call `work`, wait until stopped or a task is available, pop the highest-priority task, adjust OS thread priority, run it, restore default priority, update stats, and call `OnIdle` when the last active task completes with an empty queue. `push` and `append` call `adjust`, which drops duplicate keyed tasks and applies tag boosts. `boost` raises future and queued task priorities for matching tags. `stop` flips `ShouldStop` and wakes workers, which clear queued tasks and return.

## Dependencies
The implementation depends on `index/Background.h`, clangd logging, optional values, LLVM thread priority APIs, and wait/timeout helpers from clangd threading support available through the header.

## Integration points
`BackgroundIndex` owns a `BackgroundQueue`; worker threads run `Queue.work`, shard-loading tasks append indexing tasks, and `boostRelated` raises priority for header-related work. Progress callbacks feed indexing status reporting.

## Risks
Duplicate suppression is permanent for seen keys, intentionally limiting reindexing on repeated compile-command changes. Boost reductions do not lower already queued tasks. `OnIdle` is called outside the lock, so state can change before it returns. Stopping clears queued tasks, so shutdown discards unstarted work.

## Test/build signals
Tests should cover priority heap ordering, duplicate key dropping, boost behavior for queued and future tasks, idle notification, stop behavior, thread-priority suppression, progress stats, and timeout waiting. Build signals include LLVM thread priority and clangd wait helper availability.
