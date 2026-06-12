# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_deadlock_detector.h

## Purpose
This header implements the generic graph-based deadlock detector template used by sanitizer deadlock detection version 1.

## Important APIs/data structures
`DeadlockDetectorTLS<BV>` stores per-thread currently held locks in a bit vector, recursive lock ids, and lock acquisition contexts. `DeadlockDetector<BV>` stores global lock graph state, available and recycled nodes, an epoch, per-node user data, and edge metadata with stack and thread context. It relies on `BVGraph<BV>` from `sanitizer_bvgraph.h`.

## Control flow
New locks receive node ids from the current epoch. When nodes run out, recycled nodes are reused or the graph is flushed and the epoch advances. Before a lock acquisition, `onLockBefore` checks whether the new node can reach any currently held lock, indicating a cycle. `addEdges` records edges from held locks to the new lock. `onLockAfter`, `onTryLock`, `onUnlock`, and fast paths update thread-local held-lock state. `findPathToLock` reconstructs a shortest path for reporting.

## Dependencies
The header depends on `sanitizer_bvgraph.h`, `sanitizer_common.h`, sanitizer `CHECK` helpers, fixed-size bit-vector APIs, and sanitizer utility functions such as `Swap`.

## Integration points
`sanitizer_deadlock_detector1.cpp` instantiates this template with `TwoLevelBitVector<>` and adapts it to the abstract `DDetector` interface. Tests can also use `onLock` and `testOnly*` helpers.

## Risks
The header itself says the detector is work in progress. It has fixed capacities for recursive locks, tracked locks, and edge metadata. Epoch flushing invalidates old node ids except for epoch checks. Most methods are not thread-safe and require external synchronization.

## Test/build signals
Signals include deadlock detector unit tests for graph cycle detection, recursive lock handling, node recycling, epoch flushing, path reconstruction, and version-1 runtime integration through `DDetector`.
