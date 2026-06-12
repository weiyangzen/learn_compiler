# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepInRange.h

## Purpose

`ThreadPlanStepInRange.h` declares the plan that implements source-level step-in within one or more address ranges. It combines generic range stepping with policy for deciding whether the new frame/location is an acceptable stop.

## Important APIs and Data Structures

- `ThreadPlanStepInRange` derives from `ThreadPlanStepRange` and `ThreadPlanShouldStopHere`.
- Constructor takes an `AddressRange`, `SymbolContext`, optional step-into target, run mode, and debug-info avoidance settings.
- APIs include `ShouldStop()`, `SetAvoidRegexp()`, `SetDefaultFlagValue()`, and `IsVirtualStep()`.
- State includes `m_sub_plan_sp`, avoid regexp, prologue stepping flag, virtual-step marker, and `m_step_into_target`.

## Control Flow

On resume, the plan uses range stepping inherited from `ThreadPlanStepRange`. If execution steps into a call or inline frame, should-stop callbacks decide whether to stop, continue stepping through, step out, or avoid code without debug info. A virtual step can advance inline stack depth without executing target code.

## Dependencies

The header depends on `AddressRange`, `StackID`, `Thread`, `ThreadPlanStepRange`, `ThreadPlanShouldStopHere`, `RegularExpression`, `ConstString`, `Flags`, `LazyBool`, and `Status`.

## Integration Points

`Thread` queueing APIs create this plan for step-in commands. It shares default flags with step-through behavior and coordinates with child plans through `m_sub_plan_sp`.

## Risks

Avoid regex and no-debug policies can silently skip user-interesting code if configured incorrectly. Inline virtual stepping must preserve frame comparison semantics. Sub-plan failure should stop rather than hide execution changes.

## Test/Build Signals

Build signals include valid multiple inheritance with should-stop callbacks. Runtime signals include correct step-in target matching, avoid-regexp behavior, inline virtual stepping, and expected stops at debuggable frames.
