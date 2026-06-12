# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_deadlock_detector.h

## Purpose
This header implements the core graph-based deadlock detection engine used by sanitizer runtimes. It is the reusable algorithmic layer that tracks lock-order edges and per-thread held-lock state while leaving external synchronization and reporting policy to the backend.

## Important APIs/Data Structures
`DeadlockDetectorTLS<BV>` stores the current epoch, a bit-vector of held locks, recursive-lock side storage, and per-lock stack contexts. `DeadlockDetector<BV>` owns the global epoch, available and recycled node sets, a `BVGraph<BV>` edge graph, user data for nodes, and an `Edge` log carrying `stk_from`, `stk_to`, and `unique_tid`.

## Control Flow
The detector allocates logical nodes with `newNode`, recycling nodes or flushing the whole graph when capacity is exhausted. `onLockBefore` checks whether the new lock can already reach any currently held lock, `addEdges` records ordering edges from the held-lock set to the new node, and `onLockAfter` updates thread-local ownership. Fast paths such as `onFirstLock`, `hasAllEdges`, and `onLockFast` avoid touching global state when possible. `findPathToLock` reconstructs a shortest cycle path from the graph, and `onUnlock` only edits thread-local state.

## Dependencies
The header depends on `sanitizer_bvgraph.h`, common sanitizer utilities, and an external lock around most global detector operations. The bit-vector type is a template parameter so different storage strategies can be plugged in.

## Integration Points
Versioned deadlock-detector backends build on this header to manage mutex ids, acquire/release callbacks, and report formatting. The sanitizer runtime uses it whenever lock-order checking is enabled.

## Risks
The design is bounded: recursive locks are capped at 64 per thread, recorded locks-with-context at 128, and edge metadata at `BV::kSize * 32`. Epoch flushing invalidates old node ids, so stale ids can only be queried through `nodeBelongsToCurrentEpoch`. The header also documents that the detector is not thread-safe without external locking and that `hasAllEdges` is intentionally racy.

## Test/Build Signals
This is header-only template code, so successful instantiation by a backend is the immediate build signal. The presence of test-only helpers such as `testOnlyGetEpoch` and `testOnlyHasEdgeRaw` also shows that the file is designed to support targeted unit coverage.
