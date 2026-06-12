# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/thread_contention.cpp

## Purpose
This test stresses GWP-ASan guarded pool allocation under concurrent access. It verifies that multiple threads can repeatedly allocate, write to, observe, and deallocate guarded slots without two threads receiving the same live page at the same time.

## Important APIs/Data Structures
The file uses `gwp_asan::GuardedPoolAllocator`, `GPA->allocate`, `GPA->deallocate`, and `GPA->getAllocatorState()->maximumAllocationSize()`. Test orchestration uses `std::atomic<bool>` as a start barrier and `std::vector<std::thread>` to run workers. The fixture is `CustomGuardedPoolAllocator` from the test harness.

## Control Flow
`ThreadContention` initializes the guarded pool with one slot per thread, then calls `runThreadContentionTest`. That function creates worker threads, flips `StartingGun`, and joins all threads. Each worker busy-waits for the start flag, allocates maximum-sized guarded objects, checks the page starts as zero, writes a marker, sleeps briefly to widen the contention window, verifies the marker remains, clears it, and deallocates.

## Dependencies
Direct dependencies are the local GWP-ASan test harness plus standard `<atomic>`, `<cstdlib>`, `<thread>`, and `<vector>`. It also depends on allocator semantics that newly acquired guarded memory is zeroed or at least not concurrently shared while live.

## Integration Points
The test integrates with the GTest fixture infrastructure and the guarded pool allocator state. It exercises allocator locking, slot ownership, and deallocation reuse behavior rather than allocator crash reporting.

## Risks
The busy wait is intentionally simple but CPU-heavy. The sleep-based race amplification can be timing-sensitive on slow or oversubscribed builders. If allocator zeroing policy changes, the `EXPECT_EQ(*Ptr, 0)` assertion may need reevaluation.

## Test/Build Signals
The signal is the `CustomGuardedPoolAllocator.ThreadContention` test passing across threaded execution. Failures indicate possible allocator synchronization, slot reuse, or test-environment scheduling issues.
