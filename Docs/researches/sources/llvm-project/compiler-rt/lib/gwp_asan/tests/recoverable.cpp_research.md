# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/recoverable.cpp

## Purpose
This file tests recoverable GWP-ASan crash handling, especially one-report-per-allocation behavior under repeated and concurrent faults.

## Important APIs/Data Structures
It uses `BacktraceGuardedPoolAllocator`, captured output, helper functions for allocation/deallocation/touch, `CheckOnlyOneGwpAsanCrash`, threads, atomics, and vectors.

## Control Flow
Tests trigger double-free, invalid free, use-after-free, and overflow/underflow in recoverable mode, then repeat the same fault many times and assert no extra output. Slot-level tests consume all slots and confirm crashed slots are permanently unavailable. A threaded thrash test races multiple error types against one allocation.

## Dependencies
It depends on common/crash-handler/test harness headers plus standard threading, atomic, regex, string, and vector support.

## Integration Points
This is the main validation for `GuardedPoolAllocator::postCrashReportRecoverableOnly()` and `segv_handler_posix.cpp` recoverable behavior.

## Risks
Concurrency and signal recovery are inherently race-prone. Tests rely on report suppression through `HasCrashed` and permanent slot removal after the first crash.

## Test/Build Signals
Passing tests indicate recoverable mode reports the first error per allocation, suppresses repeats, handles all slots, and remains stable under inter-thread thrashing.
