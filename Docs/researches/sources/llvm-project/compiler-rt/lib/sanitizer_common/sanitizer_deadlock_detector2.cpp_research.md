# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_deadlock_detector2.cpp

## Purpose
This source provides deadlock detector version 2, using adjacency lists per mutex instead of the version-1 bit-matrix graph.

## Important APIs/data structures
Important constants include `kMaxNesting`, `kMaxLink`, `kL1Size`, `kL2Size`, and `kMaxMutex`. `Id`, `Link`, `ThreadMutex`, and `MutexState` model mutex ids, graph edges, per-thread held locks, and per-mutex adjacency lists. `DDPhysicalThread` owns report, visited, pending, and path arrays. `DDLogicalThread` tracks held mutex ids. `DD` implements `DDetector` and owns a two-level mutex-state table plus a free-id cache.

## Control flow
Mutex ids are allocated lazily from a free list or mmapped table pages. Before lock, recursion is detected through the owner pointer. The new mutex is appended to the logical thread's held list; for each previously held mutex, a link to the new mutex is inserted or refreshed with sequence and stack metadata. If new links were added and the new mutex has outgoing links, `CycleCheck` performs an explicit graph search from those outgoing links looking for a path back to the new mutex. After lock, write-lock ownership and recursion are recorded; successful try-locks add the mutex to the held list. Unlock removes it and clears owner state when recursion reaches zero. Destroy invalidates links by incrementing sequence and returns the id to the free list.

## Dependencies
It depends on the deadlock detector interface, sanitizer common helpers, internal mmap/allocation, placement new, atomics embedded in `DDMutex`, and `SpinMutex`/`StaticSpinMutex`.

## Integration points
It is selected by `SANITIZER_DEADLOCK_DETECTOR_VERSION == 2` and exposes the same `DDetector::Create` factory and virtual interface as version 1.

## Risks
The source contains FIXME notes around stale link checking and pending-array overflow. Fixed-size arrays scale to `kMaxMutex` and `kMaxNesting` but can be large. Sequence-based invalidation is subtle, and report contexts use raw ids in some fields rather than user mutex contexts.

## Test/build signals
Signals include version-2 builds, tests for recursive write locks, try-locks, mutex destruction/reuse sequence invalidation, long graph traversal, maximum nesting, and correct `DDReport` generation.
