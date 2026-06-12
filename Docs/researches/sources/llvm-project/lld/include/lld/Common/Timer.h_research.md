# Research: sources/llvm-project/lld/include/lld/Common/Timer.h

## Purpose
Declares lightweight hierarchical timers for reporting elapsed linker work.

## Important APIs/Data Structures
`ScopedTimer` starts/stops timing for a `Timer`; `Timer` records a name, atomic total duration, child timers, and printing helpers.

## Control Flow
Code creates a root timer and child timers, then uses scoped objects to add elapsed high-resolution time to totals. Printing walks the timer tree.

## Dependencies
Depends on LLVM `DenseMap`/`StringRef` and C++ chrono, atomic, maps, memory, and vectors.

## Integration Points
Used by timed linker phases where the older timer mechanism is enabled.

## Risks
Timers shared across threads rely on atomic totals but child ownership/printing must be externally structured. Forgetting to stop scopes can overcount.

## Test/Build Signals
Timer output tests or manual `--time` style runs provide behavioral signals; compilation catches interface drift.
