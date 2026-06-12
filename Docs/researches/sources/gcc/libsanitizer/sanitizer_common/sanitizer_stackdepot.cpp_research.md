# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stackdepot.cpp

## Purpose
This file implements the shared stack depot used by ASan and TSan to deduplicate and retrieve stack traces by integer handle. It combines a hash-based uniqueing layer with `StackStore` persistence and an optional background compression thread.

## Important APIs/Data Structures
`StackDepotNode` stores the hash, collision link, and `StackStore::Id`. Public APIs include `StackDepotPut`, `StackDepotPut_WithHandle`, `StackDepotGet`, `StackDepotGetStats`, `StackDepotPrintAll`, `StackDepotLockBeforeFork`, `StackDepotUnlockAfterFork`, `StackDepotStopBackgroundThread`, and `StackDepotTestOnlyUnmap`; `useCounts` tracks per-handle reference counts.

## Control Flow
`StackDepotPut` hashes the incoming `StackTrace`, asks the generic `StackDepotBase` to find or insert it, and `StackDepotNode::store` writes the concrete frames into `stackStore`. If that store operation completes any blocks, `compress_thread.NewWorkNotify()` either starts a helper thread or performs immediate compression depending on `common_flags()->compress_stack_depot`; lookups go back through `stackStore.Load`.

## Dependencies
It depends on sanitizer atomics, hashing, mutexes, `StackStore`, and the generic hash-table implementation in `sanitizer_stackdepotbase.h`. Configuration flows in through `common_flags()`, and threading relies on `Semaphore` and `internal_start_thread`.

## Integration Points
Allocator and bug-reporting code use depot ids instead of copying whole backtraces around. Fork hooks coordinate both the generic depot and the backing store, and stats/reporting use `StackStore::Allocated` plus `useCounts.MemoryUsage()`.

## Risks
`StackDepotNode::eq` compares only the precomputed hash, not the full stack contents, so correctness relies on collision resistance rather than explicit equality checks. The background compression thread changes memory layout asynchronously and must be stopped around `fork()` to avoid deadlocks or inconsistent reads.

## Test/Build Signals
Good signals are stable handles for repeated traces, correct retrieval after compression, and no hangs around fork/stop-thread paths. Verbose mode also reports memory reclaimed by stack-store compression.
