# Research: sources/llvm-project/lldb/source/Utility/Timer.cpp

## Purpose
Implements scoped timing instrumentation with category-level aggregation, optional nested display, and LLVM signpost emission. `Timer` records total and self time while tracking child timer duration per thread.

## Important APIs/Data Structures
Important data includes global atomic category list `g_categories`, quiet/display-depth flags, per-thread `TimerStack`, and `Timer::Category` counters for self nanoseconds, total nanoseconds, and count. APIs include `SetQuiet`, constructor/destructor, `SetDisplayDepth`, `ResetCategoryTimes`, and `DumpCategoryTimes`.

## Control Flow
Constructing a timer starts a signpost, pushes onto the thread-local stack, and optionally prints an indented label. Destruction computes total and self durations, ends the signpost, optionally prints timings, pops the stack, attributes total time to the parent as child duration, and atomically accumulates category statistics.

## Dependencies
Uses `Stream`, LLVM `ManagedStatic`, `Signposts`, atomics, mutexes, chrono, vectors, and sorting.

## Integration Points
Performance-sensitive LLDB paths can create scoped timers by category. Aggregated output can be dumped to any LLDB `Stream`.

## Risks
Destructor asserts stack nesting correctness. Category registration uses a lock-free linked list and should remain static-lifetime friendly. Quiet/display output uses stdout and a global mutex, not LLDB streams.

## Test/Build Signals
Tests should cover nested timers, child/self accounting, reset behavior, sorted dump output, quiet/display-depth printing decisions, and thread-local stack isolation.
