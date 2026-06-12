# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanStepInstruction.h

## Purpose

`ThreadPlanStepInstruction.h` declares the low-level plan for stepping a single machine instruction, optionally stepping over calls.

## Important APIs and Data Structures

- `ThreadPlanStepInstruction` derives from `ThreadPlan`.
- Constructor records `step_over`, `stop_others`, and stop/run reporting votes.
- Overrides include `ValidatePlan()`, `ShouldStop()`, `StopOthers()`, `GetPlanRunState()`, `WillStop()`, `MischiefManaged()`, `IsPlanStale()`, and `DoPlanExplainsStop()`.
- State includes the starting instruction address, stack ids, symbol-presence marker, and step-over flag.

## Control Flow

`SetUpState()` captures the current PC and frame identity before resume. The plan runs the thread for one instruction and then checks whether the stop corresponds to the expected instruction step. In step-over mode, stack ids distinguish remaining in the same frame from stepping into or out of calls.

## Dependencies

The header depends on `Thread`, `ThreadPlan`, `StackID`, LLDB address types, `Status`, and `Thread::QueueThreadPlanForStepSingleInstruction` as a friend factory.

## Integration Points

This is the primitive used by instruction-level stepping commands and by higher-level plans that fall back to single stepping when fast range stepping is unavailable.

## Risks

Stale plan detection must handle PC changes and frame changes from external stops. Step-over semantics depend on accurate stack ids and symbol information. Incorrect `StopOthers()` behavior can introduce races with other threads.

## Test/Build Signals

Signals include successful instruction step and nexti-style behavior, correct stale detection after breakpoint or signal stops, and accurate step-over handling at call instructions.
