# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_deadlock_detector1.cpp

## Purpose
This file provides deadlock-detector backend version 1, using the bit-matrix graph implementation from `sanitizer_deadlock_detector.h` and a relatively rich report that carries mutex user contexts and edge stack ids.

## Important APIs/Data Structures
`DDBV` aliases `TwoLevelBitVector<>` for the core detector. `DDLogicalThread` stores the user context, `DeadlockDetectorTLS`, a `DDReport`, and a pending-report flag. The concrete backend class `DD` implements the `DDetector` virtual interface and owns a `SpinMutex`, a `DeadlockDetector<DDBV>`, and the selected `DDFlags`.

## Control Flow
`DDetector::Create` mmaps and placement-news the backend. `MutexInit` captures the creation stack and clears the id. `MutexBeforeLock` skips trivial first-lock or already-known-edge cases, synchronizes, ensures the mutex has a current-epoch node id, checks for a cycle with `onLockBefore`, and if necessary adds edge metadata before building a report. `MutexAfterLock` uses fast paths (`onFirstLock`, `onLockFast`) before falling back to synchronized edge insertion and held-lock updates. Unlock and destroy paths remove thread-local ownership and recycle graph nodes.

## Dependencies
The file depends on the deadlock-detector interface and core graph header, internal allocation helpers, placement new, and sanitizer mutex primitives.

## Integration Points
This backend is selected when `SANITIZER_DEADLOCK_DETECTOR_VERSION == 1`. Runtimes call it through the abstract `DDetector` interface and then fetch reports with `GetReport` when a cycle has been detected.

## Risks
The file inherits the fixed-size and epoch-flush limits of the core graph engine and still contains comments marking parts of recursive-lock handling as incomplete. Cycle reports are truncated to `DDReport::kMaxLoopSize`, and when `findPathToLock` returns zero the backend can only emit a warning about an overlong cycle.

## Test/Build Signals
The implementation is compiled only for detector version 1. The placement-new factory, `report_pending` handoff, and optional second deadlock stack capture are clear build/runtime signals for this backend.
