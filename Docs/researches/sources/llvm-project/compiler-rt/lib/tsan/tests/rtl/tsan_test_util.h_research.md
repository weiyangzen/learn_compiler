# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_test_util.h

## Purpose
This header declares reusable fixtures and helper classes for TSan RTL tests.

## Important APIs/data structures
It declares `ThreadSanitizer` gtest fixture, `TestMutexBeforeInit`, `MemLoc`, `UserMutex`, `ScopedThread`, and `MainThread`. These wrap test memory locations, user-level synchronization objects, and controllable worker threads.

## Control flow
Tests create `MemLoc` instances, operate on `UserMutex` wrappers, and send events to `ScopedThread` instances for controlled cross-thread accesses. The fixture teardown verifies expected reports have occurred.

## Dependencies
It depends on gtest and the implementation in `tsan_test_util_posix.cpp` for POSIX builds.

## Integration points
Almost every RTL test includes this header. It bridges gtest assertions with TSan interface calls and the custom `OnReport` test hook.

## Risks
Helper behavior defines the semantics of many tests; a bug here can mask or create broad failures. Thread command sequencing must remain deterministic to avoid flaky race tests.

## Test/build signals
Compilation of all RTL tests validates helper declarations. Runtime failures in many tests can indicate helper event-loop or expected-report regressions.
