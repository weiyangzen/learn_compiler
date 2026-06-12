# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepThrough.h

## Purpose

`ThreadPlanStepThrough.h` declares a thread plan that steps through special code sequences, such as trampolines or runtime helpers, until execution reaches the intended return stack id.

## Important APIs and Data Structures

- `ThreadPlanStepThrough` derives from `ThreadPlan`.
- It is constructed through `Thread::QueueThreadPlanForStepThrough`.
- APIs include `ShouldStop()`, `StopOthers()`, `WillStop()`, `MischiefManaged()`, `DidPush()`, `DoPlanExplainsStop()`, and `DoWillResume()`.
- State includes a current subplan, start address, backstop breakpoint id/address, return `StackID`, and stop-others flag.

## Control Flow

On push/resume, the plan looks for an appropriate child plan to step through from the current PC. A backstop breakpoint protects against running past the expected return point. Stops are attributed either to the subplan or to the backstop breakpoint.

## Dependencies

The header depends on `Thread`, `ThreadPlan`, `StackID`, breakpoint ids, address types, and `Status` through the friend queueing API.

## Integration Points

Step-in logic can delegate to this plan when it encounters code that should be traversed transparently. It interacts with breakpoint management and child thread plans.

## Risks

Failure to set or clear the backstop breakpoint can leave hidden breakpoints in the target. If no valid subplan is found, the plan must stop rather than run unpredictably. Return stack-id matching is sensitive to inline and artificial frames.

## Test/Build Signals

Signals include successful trampoline stepping, backstop breakpoint cleanup, correct stop explanation, and no unexpected user stop while stepping through runtime helper code.
