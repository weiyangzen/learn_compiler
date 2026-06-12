# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/quarantine.h

## Purpose
`quarantine.h` implements Scudo's delayed-reuse quarantine. Freed chunks are first collected in per-thread caches and then transferred into a global quarantine, where batches are recycled only when cache or global size limits require it.

## Important APIs and Data Structures
`QuarantineBatch` stores up to `MaxCount` pointers plus the total quarantined size including the batch overhead. It supports initialization, appending, merging, and shuffling. `QuarantineCache<Callback>` is a singly linked list of batches with an atomic size counter and APIs to enqueue chunks, transfer another cache, dequeue batches, merge partially filled batches, and print stats. `GlobalQuarantine<Callback, Node>` owns the shared cache, cache and recycle mutexes, max/min/global-local limits, and public `put`, `drain`, `drainAndRecycle`, `disable`, `enable`, and `getStats` methods.

## Control Flow
A free path calls `GlobalQuarantine::put`, which appends a node to the thread-local `QuarantineCache`. Once the local cache exceeds `MaxCacheSize`, `drain` transfers it into the global cache under `CacheMutex`. If global size exceeds `MaxSize`, a thread that gets `RecycleMutex` calls `recycle`. Recycling optionally merges sparse batches to reduce batch overhead, dequeues enough batches to drop below `MinSize`, unlocks, shuffles each batch, prefetches entries, invokes `Callback::recycle` on every node, and deallocates the batch metadata through the callback.

## Dependencies
The file uses Scudo's intrusive list, hybrid mutex, scoped string formatting, thread-safety annotations, `DCHECK`/`CHECK`, `shuffle`, `PREFETCH`, and atomic relaxed operations.

## Integration Points
The callback contract is explicit: `recycle(Node *)`, `allocate(uptr)`, and `deallocate(void *)`. The combined allocator can use this to defer chunk reuse while preserving allocator-specific metadata allocation and recycling behavior. Stats integrate with the allocator's printing path through `ScopedString`.

## Risks
Batch overhead is counted against the quarantine limit, so poor merging can reduce actual quarantined user bytes. Size accounting is relaxed and assumes cache ownership rules are followed. Lock order matters: `disable` locks `RecycleMutex` before `CacheMutex`, matching the recycle path. Recycling is intentionally opportunistic through `tryLock`, so memory may remain quarantined longer under contention.

## Test and Build Signals
This template is compiled into allocator tests that include quarantine behavior. Build coverage comes from Scudo unit tests with thread-safety flags and from configurations that instantiate callbacks through the combined allocator.
