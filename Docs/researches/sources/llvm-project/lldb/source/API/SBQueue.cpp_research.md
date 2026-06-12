# Research: sources/llvm-project/lldb/source/API/SBQueue.cpp

## Purpose
`SBQueue.cpp` implements the public dispatch/work queue wrapper. It exposes queue IDs, names, kind, owning process, executing threads, pending work items, and running item counts.

## Important APIs/data structures
The private `QueueImpl` holds a weak `QueueWP`, cached `ThreadWP` vector, cached `QueueItemSP` vector, and flags indicating whether thread and pending-item lists have been fetched. Public `SBQueue` owns a shared `QueueImpl` and exposes validity, clear, set queue, ID/index/name, thread access, pending item access, running item count, process, and kind.

## Control flow
Thread and pending-item lists are lazily fetched once. Fetching requires locking the queue's process run lock with `StopLocker`; if the process is running, the fetched flag remains false and callers see zero or direct counts depending on method. Valid threads/items are cached. `GetNumPendingItems` returns the queue's direct count until full pending items have been fetched.

## Dependencies
Dependencies include `Queue`, `QueueItem`, `Process`, `Thread`, `SBProcess`, `SBQueueItem`, `SBThread`, weak/shared pointers, and instrumentation.

## Integration points
`SBQueue` is returned by `SBProcess::GetQueueAtIndex` and connects LLDB API users to dispatch queues or platform-specific asynchronous work queues.

## Risks
Cached data can become stale after first successful fetch. If the process is running, thread/item details may be unavailable. Copies share the same `QueueImpl`, including cache state. Queue validity depends on the weak pointer still locking.

## Test/build signals
Tests should cover valid/invalid queues, lazy fetch behavior, running-process behavior, pending count before and after fetch, copied wrapper shared cache, process access, and queue kind. Build signals include `Queue` thread/item API changes.
