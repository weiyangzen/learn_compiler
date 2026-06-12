# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepOut.h

## Purpose

`ThreadPlanStepOut.h` declares the plan for stepping out of a stack frame, including artificial/hidden-frame skipping, inline-frame handling, optional branch continuation, and return-value capture.

## Important APIs and Data Structures

- `ThreadPlanStepOut` derives from `ThreadPlan` and `ThreadPlanShouldStopHere`.
- Constructors support policy-based step-out and direct frame-to-parent step-out.
- APIs include `ShouldStop()`, `DidPush()`, `IsPlanStale()`, `GetReturnValueObject()`, `QueueInlinedStepPlan()`, and `CalculateReturnValue()`.
- State tracks return breakpoint id/address, starting frame ids, child plans for inline behavior, stepped-past frames, return value, and constructor errors.

## Control Flow

The plan sets a return-address breakpoint for the selected frame. On stop, it verifies whether the stop is the return breakpoint, handles inline-frame subplans if needed, optionally continues further if should-stop policy rejects the destination, and computes the return value when requested.

## Dependencies

Dependencies include `Thread`, `ThreadPlan`, `ThreadPlanShouldStopHere`, `StackID`, `Function`, `ValueObject`, `StackFrame`, `StreamString`, `LazyBool`, and `Status`.

## Integration Points

`Thread::QueueThreadPlanForStepOut` is the friend factory. The plan integrates with should-stop callbacks, breakpoint management, inline stepping plans, and expression/user stop reporting.

## Risks

Return address setup is architecture and frame sensitive. Inline frames require sequencing multiple subplans without losing user-visible stop reasons. Return-value calculation must not run when ABI/register state is insufficient.

## Test/Build Signals

Signals include correct `finish` behavior, return breakpoint cleanup, return-value availability where supported, no-debug avoidance behavior, inline-frame step-out correctness, and stale detection after stack changes.
