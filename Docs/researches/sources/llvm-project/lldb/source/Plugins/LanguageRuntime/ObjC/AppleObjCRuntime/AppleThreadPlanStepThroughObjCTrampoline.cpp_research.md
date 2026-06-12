# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleThreadPlanStepThroughObjCTrampoline.cpp

## Purpose

This file implements thread plans that step through Apple Objective-C dispatch trampolines. One plan runs a target-side lookup helper to resolve a message-send target and then runs to that implementation. The second plan handles optimized/direct dispatch helpers by stepping out while watching for nested `objc_msgSend` calls.

## Important APIs/data structures

- `AppleThreadPlanStepThroughObjCTrampoline` derives from `ThreadPlan` and orchestrates target-side implementation lookup followed by `ThreadPlanRunToAddress`.
- `PreResumeInitializeFunctionCaller` schedules lookup-function setup as a process pre-resume action.
- `m_func_sp` stores the utility function-call plan; `m_run_to_sp` stores the plan that runs to the resolved implementation.
- `m_args_addr` is the target memory address for function arguments/results.
- `m_isa_addr`, `m_sel_addr`, `m_sel_str_addr`, and `m_sel_str` identify method-cache keys and selector-string cleanup.
- `AppleThreadPlanStepThroughDirectDispatch` derives from `ThreadPlanStepOut` and installs temporary breakpoints on known Objective-C dispatch functions.
- `m_objc_step_through_sp` stores a nested trampoline step-through plan when direct dispatch falls into `objc_msgSend`.

## Control flow

`AppleThreadPlanStepThroughObjCTrampoline::DidPush` registers a pre-resume action because setting up target function-call memory can require nested allocations. `InitializeFunctionCaller` asks the trampoline handler to write dispatch arguments, gets the implementation lookup `FunctionCaller`, builds a call-function thread plan, marks it discardable, and pushes it.

`ShouldStop` is a three-stage state machine. First it waits for the utility function-call plan to complete and fails the parent plan if the call failed. Second, it fetches the returned implementation address, deallocates the result memory, ABI-fixes the address, handles zero targets and `_objc_msgForward`, updates the Objective-C method cache, and pushes a `ThreadPlanRunToAddress`. Third, once the run-to-address plan completes, it marks the plan complete and stops.

For `_objc_msgForward`, the plan queues a step-out instead of running to the forwarder. For selector strings allocated in the target, the plan deallocates the string and caches by selector string rather than selector address.

`AppleThreadPlanStepThroughDirectDispatch` constructs internal breakpoints at each known message-send dispatch address and restricts them to the current thread. Its `DoPlanExplainsStop` recognizes hits on those private breakpoints, while respecting sites that also contain user breakpoints. `ShouldStop` either completes when the base step-out finishes, delegates to a nested Objective-C trampoline plan when an `objc_msgSend` breakpoint is hit, or invokes the normal should-stop-here callback after a nested plan reaches a candidate implementation.

## Dependencies

The file depends on `AppleObjCTrampolineHandler`, `ObjCLanguageRuntime`, LLDB thread-plan classes, expression `FunctionCaller`/`UtilityFunction`, ABI, execution context, process memory management, breakpoints, and step logging.

## Integration points

`AppleObjCTrampolineHandler::GetStepThroughDispatchPlan` creates both plan types. The trampoline plan calls back into the handler for setup and into `ObjCLanguageRuntime` for method-cache updates. The direct-dispatch plan calls `GetStepThroughTrampolinePlan` on the process Objective-C runtime to create nested plans when optimized dispatch reaches a real message send.

## Risks

The plan assumes target-side helper setup succeeds during pre-resume and that target memory is deallocated after use. If the helper crashes or cannot run, the plan stops early. The method cache can be keyed by ISA/SEL address or ISA/selector string, so selector-string lifetime and canonicalization matter. Direct-dispatch breakpoints are temporary but must always be removed in the destructor. Breakpoints shared with user breakpoints intentionally stop user control, which can alter step-through behavior. The plans run with `StopOthers` false because Objective-C cache filling may require other threads, increasing concurrency exposure.

## Test/build signals

Build coverage is through the Apple ObjC runtime plugin. Runtime signals include step-in through ordinary dispatch, super dispatch, struct-return dispatch, msgForward fallback, selector-string cache insertion, optimized dispatch stepping, temporary breakpoint cleanup, and correct behavior when nested dispatch reaches code with and without debug info.
