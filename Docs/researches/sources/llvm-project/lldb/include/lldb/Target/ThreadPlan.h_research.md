# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlan.h

## Purpose

`ThreadPlan.h` defines the abstract plan-stack contract that LLDB uses to implement stepping, continuing, inferior function calls, scripted plans, and other per-thread process-control operations.

## Important APIs and Data Structures

- `ThreadPlan` derives from `UserID` and `enable_shared_from_this`.
- `ThreadPlanKind` identifies plan families without dynamic casting, including base, call-function, scripted/Python, step variants, run-to-address, step-until, and timeout plans.
- Core virtuals include `GetDescription`, `ValidatePlan`, `ShouldStop`, `ShouldReportStop`, `StopOthers`, `WillStop`, `MischiefManaged`, `GetPlanRunState`, `GetDirection`, and protected `DoWillResume`/`DoPlanExplainsStop`.
- Plan-stack controls include private/controlling flags, okay-to-discard state, completion/success state, leaf-plan behavior, stale-plan checks, report-stop/run votes, iteration counts, tracer support, and helper `PushPlan`.
- Result APIs expose return values, expression variables, and optional thread-state restoration for artificial plans.
- `ThreadPlanNull` is a base-like sentinel plan installed on destroyed threads.

## Control Flow

Plans are created through `Thread` queueing APIs, validated, pushed, and notified through `DidPush`. On resume, `WillResume`, `StopOthers`, run state, and run direction determine how the process runs. On stop, the current plan or an older plan in the stack explains the stop, `ShouldStop` decides whether execution should be reported or auto-continued, completed plans are moved to the completed stack, and discarded plans run `DidPop`. Controlling and non-discardable plans can survive unrelated stops and regain control later.

## Dependencies

The header depends on `Process`, `StopInfo`, `Target`, `Thread`, `ThreadPlanTracer`, `UserID`, status/vote/state/run-direction types, events, streams, mutexes, and strings.

## Integration Points

`Thread` owns the plan stack and exposes protected operations to plans. `ThreadList` aggregates plan decisions across threads before resume and after stops. `StopInfo` can be replaced by completed plans for user-facing reporting. Concrete plan headers such as base, call-function, run-to-address, and step plans derive from this contract.

## Risks

Plan methods are called in a strict order; setting completion in the wrong phase can report the wrong stop. `DoPlanExplainsStop` results are cached per stop, so plans must clear/cache consistently across resumes. Discard and completion cleanup must leave target state correct before the next resume. Reverse execution requires top plans to agree on direction, or incompatible plans are discarded.

## Test/Build Signals

Build signals include all concrete `ThreadPlan` subclasses implementing pure virtuals. Runtime signals include correct plan validation failure unshipping, plan completion and private stop-info reporting, auto-continue vote behavior, controlling-plan persistence, stale-plan cleanup, run-direction arbitration, and `ThreadPlanNull` preventing crashes after thread destruction.
