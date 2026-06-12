# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/locks.json

## Purpose
This file defines 4 Power10 lock and atomic-reservation PMU events. The events cover store-conditional attempts, completions, passes, failures, and successful completions around PowerPC synchronization primitives.

## Important APIs/data structures
The JSON records use `EventName`, `EventCode`, and `BriefDescription`. The event names are `PM_STCX_FAIL_FIN`, `PM_STCX_FIN`, `PM_STCX_PASS_FIN`, and `PM_STCX_SUCCESS_CMPL`.

## Control flow
Perf's Power10 event generator turns this file into aliases for lock-related event codes. At runtime, perf resolves these names and programs the PMU to count `stcx` behavior, which is central to lock-free algorithms and contended locking on PowerPC.

## Dependencies
The file depends on Power10 PMU encodings and PowerPC load-reserve/store-conditional semantics. It also depends on the Power10 map selection path and perf's ability to expose model-specific lock events.

## Integration points
These events integrate with lock contention analysis, synchronization microbenchmarks, and kernel/user workloads that rely on atomic update loops. They can be paired with cycles, branches, cache misses, and memory-source events to explain lock slowdowns.

## Risks
The distinction between failed, passed, finished, and successful `stcx` events is subtle. Misinterpreting these counters can lead to wrong conclusions about reservation loss, contention, or forward progress.

## Test/build signals
Signals include JSON validation, generated table compilation, and `perf list` showing all four aliases. Runtime smoke tests can use contended atomic increment loops and low-contention loops to verify failure and success counters respond differently.
