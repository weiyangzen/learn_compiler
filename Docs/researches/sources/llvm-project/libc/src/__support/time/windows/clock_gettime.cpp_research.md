# Research: sources/llvm-project/libc/src/__support/time/windows/clock_gettime.cpp

## Purpose
Implements POSIX-like `clock_gettime` on Windows using native timing APIs.

## Important APIs/Data Structures
Implements `internal::clock_gettime(clockid_t, timespec *)`. Uses `QueryPerformanceCounter` for monotonic time, `GetSystemTimePreciseAsFileTime` for realtime, and `GetProcessTimes`/`GetThreadTimes` for CPU clocks.

## Control Flow
A switch dispatches on the clock ID. Monotonic converts performance-counter ticks using cached frequency. Realtime converts Windows FILETIME 100ns units from the 1601 epoch to POSIX epoch. CPU clocks sum kernel and user FILETIME values. Unsupported clocks return `EINVAL`, and representational overflow returns `EOVERFLOW`.

## Dependencies
Depends on time macros, atomics, bit casting, limits, optimization macros, time units, performance counter helper, and Windows headers.

## Integration Points
Provides the Windows backend for internal and public clock-gettime wrappers.

## Risks
Epoch conversion and 100ns-to-ns arithmetic must avoid overflow. CPU time conversion depends on FILETIME layout and successful Windows API calls. `timespec` field width can limit representable times.

## Test/Build Signals
Tests should cover all supported clock IDs, unsupported IDs, monotonic non-decreasing behavior, realtime sanity, CPU time non-negativity, and overflow handling on narrow `time_t` configurations.
