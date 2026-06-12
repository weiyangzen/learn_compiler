# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanCallOnFunctionExit.h

## Purpose

`ThreadPlanCallOnFunctionExit.h` defines a small thread plan that runs a C++ callback when the current function exits.

## Important APIs and Data Structures

- `ThreadPlanCallOnFunctionExit` derives from `ThreadPlan`.
- `Callback` is `std::function<void()>`.
- Constructor captures the owning thread and callback.
- Overrides include `DidPush`, `GetDescription`, `ValidatePlan`, `ShouldStop`, `WillStop`, `DoPlanExplainsStop`, and `GetPlanRunState`.
- Private state stores the callback and the step-out subplan used to detect function exit.

## Control Flow

When pushed, the plan queues or records a step-out plan that will complete when the current function exits. Stop handling checks whether the step-out subplan explains the stop; when the function exit condition is reached, `ShouldStop` can invoke the callback and mark the plan complete according to the base `ThreadPlan` contract.

## Dependencies

The header depends on `ThreadPlan.h`, `std::function`, thread-plan shared pointers, events, stream descriptions, status, and LLDB run-state types.

## Integration Points

This plan composes with the normal thread-plan stack by using a step-out subplan. Callers that need cleanup or notification at function exit can queue it without implementing their own full stepping plan.

## Risks

The callback runs in debugger control flow during stop processing, so it must avoid unsafe re-entrancy and target-state assumptions. The subplan must remain private enough not to replace the intended user-facing stop reason accidentally. If the current frame cannot be stepped out, validation should fail cleanly.

## Test/Build Signals

Build signals include plan-stack code compiling with the callback type. Runtime signals include callback invocation exactly once at function exit, clean failure when no valid step-out plan can be queued, no callback on unrelated stops, and correct stop/report behavior when the subplan completes.
