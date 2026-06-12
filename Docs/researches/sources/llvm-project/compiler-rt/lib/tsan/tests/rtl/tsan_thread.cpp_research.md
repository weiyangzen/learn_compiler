# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_thread.cpp

## Purpose
This file tests TSan thread synchronization, detach behavior, and a disabled stress test for many threads.

## Important APIs/data structures
It uses `ThreadSanitizer`, `ScopedThread`, `MemLoc`, pthread entry functions, and gtest tests `ThreadSync`, `ThreadDetach1`, `ThreadDetach2`, and disabled `ThreadALot`.

## Control flow
The sync test creates a helper thread and validates thread start/join synchronization around memory access. Detach tests create helper threads and detach them through the test wrapper. The disabled stress test repeatedly creates pthreads that touch shared state.

## Dependencies
It depends on `tsan_test_util.h`, gtest, and POSIX pthread support for the disabled direct pthread stress helper.

## Integration points
These tests exercise `ThreadCreate`, `ThreadStart`, `ThreadFinish`, join/detach paths, and report handling for thread lifecycle.

## Risks
Detach behavior is timing-sensitive because detached threads can finish concurrently with registry updates. The disabled stress test can be expensive and flaky if enabled without care.

## Test/build signals
Passing thread RTL tests indicates create/join/detach synchronization metadata remains functional.
