# Research: sources/llvm-project/lldb/source/Target/ThreadPlanCallUserExpression.cpp

## Purpose

`ThreadPlanCallUserExpression.cpp` adapts `ThreadPlanCallFunction` for user expression evaluation, adding user-expression lifecycle notifications, materialization finalization, and dynamic-checker stop descriptions.

## Important APIs/Data Structures

The plan stores a `UserExpressionSP`, optional result/materialization state inherited from the call-function plan, and uses `DiagnosticManager`, `ExecutionContext`, `DynamicCheckerFunctions`, and `HostInfo::GetPageSize`.

## Control Flow

Construction creates a normal function-call plan with no compiler return type and marks it as a non-discardable controlling plan. `DidPush` starts the base call-function machinery and notifies the user expression that execution is starting. On completion, `MischiefManaged` finalizes JIT execution when materialization is managed, the plan succeeded, and a user expression is present. `GetRealStopInfo` can replace the stop description when dynamic checkers explain the stop address. `DoTakedown` runs base takedown and notifies the user expression that execution finished.

## Dependencies

The file depends on breakpoint/address infrastructure, expression diagnostics and dynamic checkers, `UserExpression`, process/target/thread/register/stop-info classes, `ThreadPlanRunToAddress`, host info, logging, and streams.

## Integration Points

It is the expression-specific layer above `ThreadPlanCallFunction`. User expressions receive lifecycle callbacks, and JIT materialization is finalized using the stack window around the function stack pointer. Dynamic checker functions integrate runtime diagnostics into stop descriptions.

## Risks

Expression finalization depends on correct stack bounds and successful plan completion. `DidFinishExecuting` is called after base takedown; null or reset user-expression pointers must be handled carefully. Dynamic checker descriptions can obscure the raw stop reason if applied incorrectly.

## Test/Build Signals

Tests should cover expression lifecycle callbacks, expression result materialization, failed expression calls, dynamic checker diagnostics, and cleanup after plan pop. Build signals include linkage with expression and dynamic-checker components.
