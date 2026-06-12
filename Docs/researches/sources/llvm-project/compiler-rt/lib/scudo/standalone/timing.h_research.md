# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/timing.h

## Purpose
Defines Scudo timing helpers for measuring allocator operations and periodically printing average and maximum latency by named timer.

## Important APIs/Data Structures
`Timer`, `ScopedTimer`, and `TimingManager` are the central structures; records contain accumulated nanoseconds, occurrence counts, max time, and optional nesting metadata.

## Control Flow
A caller creates or reuses a timer name through `TimingManager::getOrCreateTimer`, starts and stops a `Timer` or uses `ScopedTimer`, and the timer destructor reports accumulated time back to the manager. The manager prints all top-level timers and recursively emits nested timers when the report interval is reached or at destruction.

## Dependencies
Depends on Scudo common types, monotonic time, `HybridMutex`, `ScopedString`, thread annotations, and `inttypes` formatting macros.

## Integration Points
Allocator subsystems can wrap hot paths with named scoped timers without owning formatting or synchronization. Nested timers let a larger operation expose sub-operation costs in one report.

## Risks
Timer names and number of timers are capped; exceeding limits trips checks. `stop()` assumes `start()` was called and no nested cycle validation beyond parent handle inequality exists. Timing output is debug/diagnostic and can perturb very hot paths.

## Test/Build Signals
Build signals are C++ header compilation and thread-safety annotations. Runtime signal is formatted timing output every `PrintingInterval` reports and final `printAll()` when the manager has registered timers.
