# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/malloc_stress_transfer_test.cpp

## Purpose
`malloc_stress_transfer_test.cpp` is a small stress executable that repeatedly allocates and frees fixed-size blocks across two threads to exercise allocator ownership transfer.

## Important APIs/Data Structures
It defines `Thread()` and `main()`, uses `std::thread`, and performs raw `malloc()`/`free()` calls through a shared global pointer array.

## Control Flow
Each worker thread loops 1000 times, allocates 1000 blocks of 100 bytes into the shared array, frees them, and exits. `main()` starts two workers and joins them.

## Dependencies
It depends on the C allocator, C++ `<thread>`, and whatever sanitizer runtime or malloc replacement is active in the test environment.

## Integration Points
The executable is useful with sanitizer allocator interposition or malloc replacement libraries to stress cross-thread allocation/free behavior.

## Risks
Both threads write the same global pointer array without synchronization, so it is intentionally stress-like and can expose allocator/threading assumptions. It is not a deterministic unit test and may be unsuitable under strict data-race checking.

## Test/Build Signals
Runtime signal is process completion without allocator crashes, leaks, or deadlocks when run under the intended allocator configuration.
