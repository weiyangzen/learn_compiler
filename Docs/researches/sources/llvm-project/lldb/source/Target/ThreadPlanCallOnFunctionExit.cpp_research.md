# Research: sources/llvm-project/lldb/source/Target/ThreadPlanCallOnFunctionExit.cpp

## Purpose

`ThreadPlanCallOnFunctionExit.cpp` implements a non-user controlling helper plan that runs a callback after the current function completes.

## Important APIs/Data Structures

The main data is a stored callback and a `m_step_out_threadplan_sp` pointing to the queued step-out plan. It derives directly from `ThreadPlan` with kind `eKindGeneric`.

## Control Flow

When pushed, the plan queues a `ThreadPlanStepOut` through `Thread::QueueThreadPlanForStepOut`, configured to stop other threads and vote `eVoteNo` for stop reporting. `ShouldStop` watches for that step-out plan to complete; when complete, it invokes the callback, clears the subplan pointer, marks itself complete, and returns false so the debugger does not publicly stop just because the callback ran. The plan itself never explains a stop.

## Dependencies

The implementation only includes its own header; all used types are available there or through transitive declarations. Runtime behavior depends on `Thread`, `Status`, and the step-out plan queueing API.

## Integration Points

This plan delegates actual function-exit detection to the step-out machinery. It fits into the generic thread-plan stack as a helper below the real top plan and is intended for internal callback scheduling.

## Risks

The callback runs during stop processing, so it must not assume a public stopped state or perform unsafe re-entrant operations. If the step-out plan fails to queue or complete, the callback will not run. Returning false is intentional but can be surprising if callers expect a visible stop.

## Test/Build Signals

Tests should verify that the callback fires exactly once after stepping out, that no public stop is reported solely for this helper, and that the plan is marked complete and discarded after callback execution.
