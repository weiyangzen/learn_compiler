# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepOverRange.h

## Purpose

`ThreadPlanStepOverRange.h` declares source-range step-over behavior. It advances through a range without entering calls and can resume all threads after timeout when fast stepping discovers potentially blocking calls.

## Important APIs and Data Structures

- `ThreadPlanStepOverRange` derives from `ThreadPlanStepRange` and privately mixes in `ThreadPlanShouldStopHere` and `TimeoutResumeAll`.
- Constructor takes a range, symbol context, run mode, and no-debug avoidance policy.
- APIs include `SetStopOthers()`, `ShouldStop()`, `DidPush()`, `DoWillResume()`, and `DoPlanExplainsStop()`.
- State includes static default flags, first-resume tracking, and `m_run_mode`.

## Control Flow

The plan starts with range stepping, using inherited branch breakpoints or single-stepping to stay within the source range. On push it can install a single-thread timeout. On resume it restores or pushes timeout state and applies step-over policy when calls or no-debug code are encountered.

## Dependencies

Dependencies include `AddressRange`, `StackID`, `Thread`, `ThreadPlanStepRange`, `ThreadPlanShouldStopHere`, `TimeoutResumeAll`, `SymbolContext`, and `LazyBool`.

## Integration Points

It backs source-level `next` behavior and shares range-stepping machinery with step-in plans. Timeout integration connects it to single-thread execution recovery.

## Risks

Context equivalence determines whether stepping remains in the intended logical location. Incorrect timeout handling can either mask deadlocks or unnecessarily resume all threads. Fast stepping over direct-return calls changes stop-others constraints.

## Test/Build Signals

Signals include correct `next` behavior across calls, no-debug avoidance, timeout plan creation on push, and stable behavior with stop-others/run-all modes.
