# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_adaptive_delay.h

## Purpose
Declares the adaptive delay public hook surface, per-thread state, and fixed-point percentage helper.

## Important APIs/Data Structures
Important APIs are `AdaptiveDelay::Init`, `SyncOp`, `AtomicOpFence`, `AtomicOpAddr`, `AfterThreadCreation`, `BeforeChildThreadRuns`, `AdaptiveDelayState`, and `Percent`.

## Control Flow
Inline public hooks check the static enabled flag and dispatch to implementation methods. `AdaptiveDelayState` is embedded in thread state for budget and random state. `Percent` supports ratio construction, comparisons, subtraction/division, and probabilistic checks.

## Dependencies
Depends on sanitizer common/internal definitions and the runtime-provided current-thread state used by the implementation.

## Integration Points
Included by TSan runtime paths that want low-overhead conditional delay calls.

## Risks
The inline guard must remain cheap for default-disabled builds. `Percent::FromRatio` has overflow-avoidance behavior that loses precision in extreme ratios.

## Test/Build Signals
Build signal is matching implementation definitions in `tsan_adaptive_delay.cpp` and `ThreadState` layout compatibility. Runtime signal comes only when enabled by flags.
