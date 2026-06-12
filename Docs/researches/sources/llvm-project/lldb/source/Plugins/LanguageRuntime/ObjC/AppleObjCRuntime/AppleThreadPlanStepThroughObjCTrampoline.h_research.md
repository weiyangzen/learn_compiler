# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleThreadPlanStepThroughObjCTrampoline.h

## Purpose

This header declares the thread plans used by LLDB to step through Apple Objective-C dispatch code and land in the actual method implementation where possible.

## Important APIs/data structures

- `AppleThreadPlanStepThroughObjCTrampoline` derives from `ThreadPlan` and owns the state for implementation lookup plus run-to-target stepping.
- Public overrides include `GetDescription`, `ValidatePlan`, `GetPlanRunState`, `ShouldStop`, `StopOthers`, `MischiefManaged`, `DidPush`, and `WillStop`.
- `PreResumeInitializeFunctionCaller` is the static callback used to defer helper setup until resume.
- `AppleThreadPlanStepThroughDirectDispatch` derives from `ThreadPlanStepOut` for optimized dispatch functions that may or may not call `objc_msgSend`.
- Direct-dispatch state includes private message-send breakpoints, a nested Objective-C step-through plan, and an `m_at_msg_send` flag.

## Control flow

The trampoline plan is initialized with dispatch values and cache keys supplied by the trampoline handler. After push, it sets up a target-side lookup call, waits for that call to complete, fetches the implementation address, and queues a run-to-address plan. The direct-dispatch plan starts as a step-out plan with extra dispatch breakpoints; when it hits one, it queues a nested Objective-C trampoline step plan.

## Dependencies

The header depends on `AppleObjCTrampolineHandler`, LLDB `ThreadPlan`, `ThreadPlanStepInRange`, `ThreadPlanStepOut`, `ThreadPlanShouldStopHere`, `Value`, address, state, and thread-plan pointer types.

## Integration points

Only the trampoline handler needs to construct these plans. The plans integrate with process pre-resume actions, function-call plans, run-to-address plans, Objective-C method caching, breakpoint management, and LLDB's should-stop-here callbacks.

## Risks

Both classes hold references to `AppleObjCTrampolineHandler`, so handler lifetime must exceed plan lifetime. The trampoline plan stores target memory addresses requiring cleanup by the implementation. The direct-dispatch plan owns temporary breakpoints that must be removed. `StopOthers` returns false, which is required for Objective-C runtime behavior but can allow concurrent state changes during stepping.

## Test/build signals

Compilation validates inheritance and override signatures. Runtime stepping tests should cover ordinary and optimized Objective-C dispatch, nested `objc_msgSend`, cleanup of temporary breakpoints, plan descriptions, and behavior when lookup returns `_objc_msgForward`.
