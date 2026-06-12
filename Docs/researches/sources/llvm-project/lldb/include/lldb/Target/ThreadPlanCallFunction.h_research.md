# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanCallFunction.h

## Purpose

`ThreadPlanCallFunction.h` defines the thread plan that calls a function in the inferior process, manages debugger-injected call setup/takedown, hides expected internal stops, and extracts return values.

## Important APIs and Data Structures

- Constructors accept a target function `Address`, optional return `CompilerType`, raw address arguments, and `EvaluateExpressionOptions`.
- Overrides implement standard plan behavior: description, validation, stop/report decisions, run state, `DidPush`, `WillStop`, `MischiefManaged`, `DidPop`, thread-state restoration, destroyed-thread handling, and stop-other control.
- Return and state APIs include `GetReturnValueObject`, `GetFunctionStackPointer`, `GetRealStopInfo`, `GetStopAddress`, and `RestoreThreadState`.
- Protected helpers include register-state reporting, `DoPlanExplainsStop`, `SetReturnValue`, constructor setup through `ABI`, `DoTakedown`, breakpoint setup/cleanup, and breakpoint stop explanation.
- Important state includes function/start addresses, function stack pointer, subplan, language runtimes, thread checkpoint, real stop info, constructor errors, return value object, takedown guard, exception breakpoint flags, and stop address.

## Control Flow

Construction prepares an ABI-backed function call and stores the original thread state. On push, the plan sets breakpoints or subplans needed to run the inferior function. Stops during the call are interpreted as expected completion, breakpoint/exceptions to ignore or trap, or real interruptions. On completion or discard, `DoTakedown` runs once, restores state as needed, clears temporary breakpoints, records the real stop info, and extracts a return value through ABI logic when requested.

## Dependencies

The header depends on `Thread`, `ThreadPlan`, LLDB private types, LLVM `ArrayRef`, `Address`, `CompilerType`, `EvaluateExpressionOptions`, `ABI`, `LanguageRuntime`, `ValueObject`, `StopInfo`, and thread-state checkpoints.

## Integration Points

Expression evaluation, utility calls, breakpoint-condition evaluation, and language runtimes queue this plan through `Thread`. `ThreadPlanCallFunctionUsingABI` and `ThreadPlanCallUserExpression` derive from it. `StopInfo` exposes completed plan return values and expression variables to clients.

## Risks

Inferior calls mutate registers, stack, breakpoints, and language-runtime exception handling. Takedown must be idempotent and must run on discard as well as success. Ignoring breakpoints or trapping exceptions is controlled by options and can hide real stops if wrong. Return-value extraction depends on ABI and valid return type metadata.

## Test/Build Signals

Build signals include expression and function-caller code compiling with the plan. Runtime signals include successful inferior calls with and without return values, unwind-on-error restoring registers/stack, breakpoint/exception handling matching options, stop address recorded on completion, no leaked temporary breakpoints, and correct behavior when the thread is destroyed mid-call.
