# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_deadlock_detector_test.cpp

## Purpose
This unit test exercises `sanitizer_deadlock_detector.h`, validating graph-based lock-order cycle detection across several bit-vector backends used by the sanitizer runtimes.

## Important APIs/Data Structures
The file instantiates `DeadlockDetector<BV>` and `DeadlockDetectorTLS<BV>` through a `ScopedDD` helper. It tests `BasicBitVector<u8>`, default `BasicBitVector`, default `TwoLevelBitVector`, and a small `TwoLevelBitVector<3, BasicBitVector<u8>>`. Core APIs under test include `newNode`, `removeNode`, `onLock`, `onUnlock`, `findPathToLock`, `getData`, `removeEdges`, and epoch inspection via `testOnlyGetEpoch`.

## Control Flow
Template helpers build lock-order histories, unlock them, and then attempt reverse acquisitions to trigger cycles. Later cases remove nodes, exhaust detector capacity to force epoch changes, validate try-lock behavior, first-lock shortcuts, recursive locking, lock-context tracking, and edge removal.

## Dependencies
It depends on sanitizer common deadlock detector internals, `sanitizer_test_utils.h`, GoogleTest, and STL containers for reference sets and temporary paths.

## Integration Points
The tests model how ThreadSanitizer and other runtimes record currently held locks per thread and shared lock-order edges globally. The same test body is reused across bit-vector implementations, making it a compatibility check for detector storage backends.

## Risks
The test reaches into test-only epoch state and assumes detector capacity behavior. Failures can indicate real cycle-detection regressions, but some cases are sensitive to implementation details such as node reuse and edge flushing.

## Test/Build Signals
Built as part of sanitizer_common unit tests. Passing signals that lock-order graph updates, node recycling, cycle path reporting, and TLS lock-state handling remain coherent across supported bit-vector implementations.
