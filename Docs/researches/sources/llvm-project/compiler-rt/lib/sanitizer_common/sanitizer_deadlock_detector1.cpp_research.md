# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_deadlock_detector1.cpp

## Purpose
This source provides deadlock detector version 1, based on an NxN adjacency bit-matrix graph implemented by `DeadlockDetector<TwoLevelBitVector<>>`.

## Important APIs/data structures
`DDPhysicalThread` is empty in version 1. `DDLogicalThread` stores user thread context, `DeadlockDetectorTLS`, a pending `DDReport`, and a report flag. `DD` implements the `DDetector` interface with a `SpinMutex`, `DeadlockDetector<DDBV>`, and `DDFlags`.

## Control flow
`DDetector::Create` mmaps and constructs `DD`. Mutex initialization records creation stack and clears the id. Before locking, the detector skips first-lock and already-known-edge fast cases, then under the global mutex ensures the mutex has a current node id, checks for held recursion, and reports if adding the lock would form a cycle. After locking, it records optional second stack traces, tries thread-local fast paths, then under lock adds graph edges and marks the lock held. Unlock removes the held lock from TLS. Destroy recycles the graph node. `GetReport` returns and clears a pending report.

## Dependencies
It depends on `sanitizer_deadlock_detector_interface.h`, `sanitizer_deadlock_detector.h`, internal allocator APIs, placement new, and `sanitizer_mutex.h`.

## Integration points
Higher-level sanitizer mutex instrumentation calls the `DDetector` virtual methods. Reports are emitted through the shared `DDReport` structure consumed by sanitizer diagnostics.

## Risks
The global graph requires external locking for mutating paths; fast paths are intentionally racy but conservative. Recursive locking is only partly checked. Reports are capped at `DDReport::kMaxLoopSize`, and cycles longer than the local path buffer are warned and skipped.

## Test/build signals
Signals include builds with `SANITIZER_DEADLOCK_DETECTOR_VERSION == 1`, tests for two-lock and multi-lock cycles, recursive locks, try-lock behavior, mutex destruction/reuse, and report stack/context contents.
