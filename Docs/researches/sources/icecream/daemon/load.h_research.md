# Research: sources/icecream/daemon/load.h

## Purpose
This header declares the daemon’s host-statistics collection entry point. It provides the narrow public interface used to populate scheduler-facing load data.

## Important APIs/Data Structures
The sole declaration is `fill_stats(unsigned long &myidleload, unsigned long &myniceload, unsigned int &memory_fillgrade, StatsMsg *msg, unsigned int hint)`. The signature shows that some values are returned directly by reference even when `msg` is null, while richer scheduler data is written into `StatsMsg`.

## Control Flow
The header contains no runtime logic. It communicates that the implementation performs both direct return-value updates and optional message filling in one call.

## Dependencies
It includes `comm.h` for `StatsMsg`. That keeps the visible dependency surface small while still tying the API directly to Icecream protocol data structures.

## Integration Points
Daemon scheduling/reporting code calls this function to gather current CPU idle load, nice load, memory pressure, and smoothed load averages. The `hint` argument exists specifically for environments where the implementation must approximate load rather than query it from the OS.

## Risks
The single-call API is compact but hides significant platform complexity behind a simple signature, which can make call sites assume the function is cheap or side-effect free when it is not. Because the implementation uses static state for some paths, callers should also assume it is process-global rather than purely functional.

## Test/Build Signals
There are no direct test hooks in the header. The interface itself signals that integration tests should cover both `msg != nullptr` and `msg == nullptr` usage, plus the hinted fake-load path on systems without `getloadavg()`.
