# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanCallUserExpression.h

## Purpose

`ThreadPlanCallUserExpression.h` defines the call-function plan variant used to execute a user expression, keeping the originating `UserExpression` alive and managing materialized expression results.

## Important APIs and Data Structures

- `ThreadPlanCallUserExpression` derives from `ThreadPlanCallFunction`.
- The constructor accepts a thread, expression function address, raw arguments, expression options, and a `UserExpressionSP`.
- Overrides include description, `DidPush`, `DidPop`, `GetRealStopInfo`, `MischiefManaged`, `GetExpressionVariable`, and protected `DoTakedown`.
- `TransferExpressionOwnership` switches materialization ownership to the plan.
- State includes `m_user_expression_sp`, `m_manage_materialization`, and `m_result_var_sp`.

## Control Flow

Expression evaluation queues this plan around a compiled expression function. The plan inherits inferior-call setup, stop interpretation, and takedown from `ThreadPlanCallFunction`, but it also owns the `UserExpressionSP` for the plan lifetime. If ownership is transferred, takedown captures or releases the materialized expression result into `m_result_var_sp` so completed-plan queries can surface it later.

## Dependencies

The header depends on `Thread`, `ThreadPlan`, `ThreadPlanCallFunction`, LLDB private declarations, LLVM `ArrayRef`, `Address`, `EvaluateExpressionOptions`, `UserExpression`, and `ExpressionVariable`.

## Integration Points

`Target::EvaluateExpression` and expression parser/runtime code use this plan for user expressions that must run in the inferior. `Thread` completed-plan APIs expose `GetExpressionVariable`, and `StopInfo` extraction helpers can retrieve expression variables from completed plans.

## Risks

Expression materialization lifetime is delicate: transferring ownership at the wrong time can leak or destroy values prematurely. User-expression stops may outlive the command that launched them if a breakpoint is hit, so result retrieval must survive deferred completion. Real stop info must remain available when expression execution is interrupted by a user-visible event.

## Test/Build Signals

Build signals include expression execution code compiling against this subclass. Runtime signals include user expressions completing with persistent results, ownership transfer preserving result variables, breakpoint interruption preserving real stop info, `DidPop` cleanup on discard, and inherited call-function state restoration after expression failure.
