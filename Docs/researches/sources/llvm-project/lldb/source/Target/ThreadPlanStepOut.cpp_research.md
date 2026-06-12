# Research: sources/llvm-project/lldb/source/Target/ThreadPlanStepOut.cpp

## Purpose
`ThreadPlanStepOut.cpp` implements LLDB's "finish" or step-out behavior. It finds the caller frame, plants a temporary return-address breakpoint, handles artificial/hidden and inlined frames, optionally advances to the next branch, and can capture a function return value through the ABI.

## Important APIs and data structures
- `ThreadPlanStepOut` derives from `ThreadPlan` and `ThreadPlanShouldStopHere`.
- `ComputeTargetFrame()` skips artificial and hidden frames and records them in `m_stepped_past_frames`.
- `SetupReturnAddress()` records `m_step_out_to_id`, `m_immediate_step_from_id`, `m_return_addr`, and `m_return_bp_id`.
- `m_step_out_to_inline_plan_sp`, `m_step_through_inline_plan_sp`, and `m_step_out_further_plan_sp` are child plans for inline and should-stop-here decisions.
- `m_return_valobj_sp` is filled by `CalculateReturnValue()` when `gather_return_value` is requested.

## Control flow
Construction records the current PC, computes the target return frame, and calls `SetupReturnAddress()`. For normal frames, `SetupReturnAddress()` computes the caller frame code address, optionally advances it to the next branch instruction, validates executable permissions, and creates an internal breakpoint of kind `step-out`. For inline frames, it queues a nested step-out or builds a step-over-range plan for the inline block. `DoPlanExplainsStop()` claims stops at the internal return breakpoint unless a user breakpoint at the same site should be reported. `ShouldStop()` delegates to child plans when present, runs should-stop-here callbacks, computes return values, and may queue another step-out if the callback says to continue. `DoWillResume()` enables the return breakpoint, while `WillStop()` disables it to avoid exposing internal stepping breakpoints after stops. `MischiefManaged()` removes the breakpoint and completes the base plan.

## Dependencies
The implementation uses `Breakpoint`, `Block`, `Function`, `Symbol`, `Type`, `ABI`, `Process`, `RegisterContext`, `StopInfo`, `Target`, `ThreadPlanStepOverRange`, `ThreadPlanStepThrough`, and `ValueObjectConstResult`. It also depends on process memory permission queries and target address resolution.

## Integration points
This plan is a core Target stepping primitive used by user step-out commands and by step-over recovery logic. It integrates with `ThreadPlanShouldStopHere` callbacks for language/runtime-specific stepping policy, with `ThreadPlanStepOverRange` for inline-frame traversal, and with `ABI::GetReturnValueObject()` for return-value capture.

## Risks
Return-address computation depends on correct unwind and frame code-address information. Hardware breakpoints that fail to resolve invalidate the plan. Inline stepping uses block range metadata, so bad debug info can cause validation failure or premature completion. The plan deliberately declines to explain a stop when a user breakpoint is also present at the return site, which is correct for user visibility but means callers must tolerate completion without owning the public stop reason.

## Test/build signals
Build signals include successful compilation with breakpoint, symbol, target, and ABI headers. Tests should cover stepping out of regular functions, artificial/hidden frames, inlined frames, no-debug avoidance policy, return-value gathering, user breakpoints sharing the return address, and hardware-breakpoint failure paths. Step logs should show temporary `step-out` breakpoints being created and removed.
