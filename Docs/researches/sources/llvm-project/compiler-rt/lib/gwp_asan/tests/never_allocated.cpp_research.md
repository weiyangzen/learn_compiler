# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/never_allocated.cpp

## Purpose
This file tests crash reporting for faults in guarded-pool slots that were never allocated, especially in recoverable mode.

## Important APIs/Data Structures
It uses `BacktraceGuardedPoolAllocatorDeathTest`, `GPA.allocate`, `GPA.deallocate`, `TouchMemory`-style direct writes, `CheckOnlyOneGwpAsanCrash`, and crash-report text matching.

## Control Flow
The test allocates and frees one page, then touches a guard page in a different never-allocated slot. Non-recoverable mode expects death with an unknown-crash message; recoverable mode checks one report, suppresses repeated bad-pool reports, then verifies a real double-free on the original pointer still reports once.

## Dependencies
It depends on common/crash-handler/test harness headers and `sysconf(_SC_PAGESIZE)`.

## Integration Points
This exercises `segv_handler_posix.cpp` handling for `__gwp_asan_get_metadata()` returning null and allocator recoverable-mode suppression.

## Risks
Unknown pool accesses can otherwise cause null dereferences in report code or spam reports. Address arithmetic assumes adjacent page/slot layout.

## Test/Build Signals
Passing tests indicate never-allocated pool faults are reported safely and repeated unknown faults are suppressed without blocking later real allocation reports.
