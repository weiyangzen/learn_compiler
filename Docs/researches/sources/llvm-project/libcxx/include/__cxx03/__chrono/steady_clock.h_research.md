# Research: sources/llvm-project/libcxx/include/__cxx03/__chrono/steady_clock.h

## Purpose
`steady_clock.h` declares libc++'s monotonic `std::chrono::steady_clock` for C++03 mode.

## Important APIs/Data Structures
`steady_clock` exposes `rep`, `period`, `duration`, `time_point`, static `is_steady = true`, and exported static `now()`.

## Control Flow
The header only declares the clock shape; `now()` is defined in the libc++ library implementation and returns a monotonic time point.

## Dependencies
It depends on `duration`, `time_point`, and config macros. It is gated by monotonic-clock availability in the broader configuration.

## Integration Points
Condition variables and timeout code use `steady_clock` to avoid system-clock adjustments affecting relative waits. It is also the preferred backing for `high_resolution_clock` when available.

## Risks
The exported `now()` implementation must use a truly monotonic platform source. ABI visibility of the class and symbol must remain stable.

## Test/Build Signals
Build/link signals include resolving `steady_clock::now()`. Runtime tests should verify monotonic non-decreasing behavior and `is_steady` being true.
