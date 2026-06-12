# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCTrampolineHandler.h

## Purpose

This header declares the Apple Objective-C trampoline handler used to step through Objective-C message dispatch. It exposes the small public API needed by the runtime and thread plans while keeping dispatch lookup code generation, vtable parsing, symbol maps, and function-caller state private.

## Important APIs/data structures

- `AppleObjCTrampolineHandler` is constructed from a process and Objective-C module.
- `GetStepThroughDispatchPlan` returns a thread plan for the current dispatch site.
- `GetLookupImplementationFunctionCaller` exposes the compiled utility function caller to the step-through plan.
- `AddrIsMsgForward` identifies `_objc_msgForward` and `_objc_msgForward_stret` targets.
- `DispatchFunction` records dispatch symbol properties: name, stret return, super dispatch, super2 dispatch, and fixup state.
- `SetupDispatchFunction` writes target-side function-call arguments for implementation lookup.
- `FindDispatchFunction` and `ForEachDispatchFunction` expose dispatch-symbol classification.
- Nested `AppleObjCVTables`, `VTableRegion`, and `VTableDescriptor` model Objective-C runtime vtable trampoline regions.

## Control flow

The runtime asks `GetStepThroughDispatchPlan` to classify the current PC and create an appropriate plan. `AppleThreadPlanStepThroughObjCTrampoline` later calls `SetupDispatchFunction`, receives the target argument address, then uses `GetLookupImplementationFunctionCaller` to execute the injected lookup helper. `AppleThreadPlanStepThroughDirectDispatch` calls `ForEachDispatchFunction` to install temporary breakpoints on message-send dispatch functions.

## Dependencies

The header depends on LLDB public/private types, `UtilityFunction`, maps, vectors, mutexes, and callbacks. It forward-declares most LLDB classes through included LLDB headers and leaves implementation details to the `.cpp`.

## Integration points

This class bridges `AppleObjCRuntime`, Objective-C thread plans, the LLDB expression engine, target breakpoints, and `ObjCLanguageRuntime` method caching. The vtable helper also integrates with libobjc's `gdb_objc_trampolines` metadata and the runtime's change notification function.

## Risks

The public API assumes the handler remains alive while thread plans reference it. `GetLookupImplementationFunctionCaller` assumes `SetupDispatchFunction` has initialized `m_impl_code`. Dispatch maps are address-keyed and must be refreshed only through construction or vtable updates. The mutex protects utility function creation but not all handler state, so callers need to follow the intended single-process stepping flow.

## Test/build signals

Compilation of the Apple ObjC runtime plugin verifies declarations against the implementation. Runtime test signals include direct dispatch stepping, message-send cache hits, msgForward handling, and absence of stale internal vtable breakpoints after handler teardown.
