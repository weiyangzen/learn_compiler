# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepUntil.h

## Purpose

`ThreadPlanStepUntil.h` declares a plan that runs a thread until one of a set of target addresses is reached, while tracking whether execution stepped out of the starting frame.

## Important APIs and Data Structures

- `ThreadPlanStepUntil` derives from `ThreadPlan`.
- Constructor accepts an address list, stop-others flag, and frame index.
- APIs include `ShouldStop()`, `StopOthers()`, `GetPlanRunState()`, `WillStop()`, `MischiefManaged()`, `AnalyzeStop()`, `DoWillResume()`, and `DoPlanExplainsStop()`.
- State includes starting stack id, step-from instruction, return breakpoint, until-point breakpoint map, and flags for stepped-out, should-stop, analyzed, and explains-stop.

## Control Flow

The plan sets breakpoints at requested until addresses and likely a return breakpoint for the starting frame. On each stop, `AnalyzeStop()` determines whether the stop was an until point, a return/step-out condition, or unrelated, then sets stop/explanation flags.

## Dependencies

Dependencies include `Thread`, `ThreadPlan`, `StackID`, event and stop-info types, address/breakpoint ids, `llvm::ArrayRef`, and `std::map`.

## Integration Points

It backs “thread until” style commands and cooperates with thread-plan stop attribution and breakpoint cleanup.

## Risks

All temporary breakpoints must be cleared even if the plan is discarded. Address lists must be valid in the current target address space. Step-out detection depends on stable stack ids.

## Test/Build Signals

Signals include stopping at each requested address, correct behavior when returning before an until point, temporary breakpoint cleanup, and no false stop explanation for unrelated events.
