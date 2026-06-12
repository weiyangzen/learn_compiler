# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepInstruction.cpp

## Purpose
`ThreadPlanStepInstruction.cpp` implements LLDB's single-instruction stepping plan. It supports both instruction step-into and instruction step-over, tracks the starting PC and stack identity, and decides whether to stop, continue, or queue a step-out plan after accidentally entering a callee.

## Important APIs and data structures
- `ThreadPlanStepInstruction` derives from `ThreadPlan` with kind `eKindStepInstruction`.
- `SetUpState()` captures `m_instruction_addr`, the current `m_stack_id`, whether the starting frame has a symbol, and the parent frame stack ID.
- `m_step_over` selects step-over versus step-into behavior.
- `m_iteration_count` is enabled through `m_takes_iteration_count` and decremented after each successful instruction movement.
- `m_status` records failures from queued helper plans, especially step-out plans used by step-over.

## Control flow
Construction initializes the base plan, stores stepping mode, enables iteration counts, and calls `SetUpState()`. `DoPlanExplainsStop()` claims trace and none stop reasons. `IsPlanStale()` compares the current frame to the captured start frame and marks the plan complete when the PC advances into the next-instruction window. `ShouldStop()` handles the main state machine: step-into stops after the PC changes and the iteration count reaches zero, while step-over continues in the same frame, resets state for repeated iterations, or queues `QueueThreadPlanForStepOutNoShouldStop()` when a real callee was entered. `MischiefManaged()` reports completion to the base class once `SetPlanComplete()` has been reached.

## Dependencies
This file depends on `Process`, `RegisterContext`, `StopInfo`, `Target`, `StackFrame`, `StackID`, `Stream`, and LLDB step logging. It uses target architecture information to bound the expected size of the next instruction and uses thread stack-frame APIs to distinguish same-frame, younger-frame, and older-frame progress.

## Integration points
The plan is queued by thread stepping commands and by higher-level plans needing instruction granularity. It integrates with `Thread::QueueThreadPlanForStepOutNoShouldStop()` to recover from step-over entering a real function. It reports run state as `eStateStepping`, honors `StopOthers()`, and contributes normal `ThreadPlan` lifecycle callbacks such as `DoPlanExplainsStop`, `ShouldStop`, `IsPlanStale`, `WillStop`, and `MischiefManaged`.

## Risks
The step-over path relies heavily on `StackID` comparisons and symbol availability; code without symbols can force conservative stops when stack identity changes unexpectedly. The next-instruction completion check assumes the new PC is within the architecture maximum opcode size after the starting address, which can be fragile for unusual control-flow instructions. Inlined frames require special handling to avoid stepping out of inline call stacks, and incorrect inline frame metadata could make the plan stop too early or queue an unnecessary step-out.

## Test/build signals
Build coverage should compile this file with the Target library and the `ThreadPlanStepInstruction` header. Behavioral tests should exercise instruction step-into, instruction step-over over a call, iteration counts, stepping in code without symbols, and stepping across inlined frames. Useful runtime signals are LLDB step logs showing completed single-instruction plans and queued step-out recovery plans.
