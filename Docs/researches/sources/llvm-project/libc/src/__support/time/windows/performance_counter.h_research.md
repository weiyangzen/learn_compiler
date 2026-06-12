# Research: sources/llvm-project/libc/src/__support/time/windows/performance_counter.h

## Purpose
Caches the Windows high-resolution performance counter frequency.

## Important APIs/Data Structures
`performance_counter::get_ticks_per_second()` uses a static atomic `long long frequency`.

## Control Flow
The function loads the cached frequency with relaxed ordering. If unset, it calls `QueryPerformanceFrequency`, stores the result relaxed, and returns it. Multiple threads may redundantly initialize to the same value.

## Dependencies
Depends on libc atomics/common support and Windows headers.

## Integration Points
Used by Windows `clock_gettime` to convert performance counter ticks to seconds and nanoseconds.

## Risks
Assumes `QueryPerformanceFrequency` always succeeds on supported Windows versions. Relaxed ordering is acceptable for a stable scalar but can allow redundant calls.

## Test/Build Signals
Tests should verify the returned frequency is positive and stable across repeated calls and threads.
