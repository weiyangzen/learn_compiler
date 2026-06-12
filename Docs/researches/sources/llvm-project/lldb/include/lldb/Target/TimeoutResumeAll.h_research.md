# Research: sources/llvm-project/lldb/include/lldb/Target/TimeoutResumeAll.h

## Purpose

`TimeoutResumeAll.h` declares a small mixin that lets thread plans opt into single-thread execution timeout recovery, using `ThreadPlanSingleThreadTimeout`.

## Important APIs and Data Structures

- `TimeoutResumeAll` stores a `Thread &` and a shared `ThreadPlanSingleThreadTimeout::TimeoutInfo`.
- `PushNewTimeout()` creates a new timeout plan for the thread.
- `ResumeWithTimeout()` recreates/resumes timeout handling from prior state.

## Control Flow

An opt-in plan calls `PushNewTimeout()` from `DidPush()` and `ResumeWithTimeout()` from `DoWillResume()`. The shared timeout info preserves state across timeout plan creation/destruction, allowing the parent plan to continue the timeout workflow after internal stops.

## Dependencies

This header depends directly on `ThreadPlanSingleThreadTimeout.h`, which brings in `Thread`, `ThreadPlan`, event/state utilities, and C++ threading primitives.

## Integration Points

`ThreadPlanStepOverRange` uses this mixin to recover from potential deadlocks while stepping with other threads stopped. Other thread plans can adopt the same pattern without knowing timeout plan internals.

## Risks

The mixin assumes the referenced `Thread` outlives it. Plans must call the two methods at the right lifecycle points; otherwise timeout state may not be installed or restored. Shared `TimeoutInfo` state is part of the parent plan contract.

## Test/Build Signals

Signals include successful compilation for multiple-inheritance users, timeout plan installation on plan push, restored timeout behavior on resume, and no timeout plan leaks after parent plan completion.
