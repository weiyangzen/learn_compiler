# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCTrampolineHandler.cpp

## Purpose

This file implements Objective-C dispatch trampoline handling for the Apple runtime. Its job is to recognize when a thread is stopped in an Objective-C message-send trampoline, determine the eventual method implementation address, and return a thread plan that steps to that implementation instead of forcing the user through libobjc dispatch machinery.

## Important APIs/data structures

- `AppleObjCTrampolineHandler` owns dispatch symbol maps, the injected implementation-lookup utility function, and Objective-C vtable-region metadata.
- `g_lookup_implementation_function_common_code` plus stret/no-stret suffixes form the C utility function `__lldb_objc_find_implementation_for_selector`, which runs in the target and calls `class_getMethodImplementation` or `class_getMethodImplementation_stret`.
- `AppleObjCVTables` tracks `gdb_objc_trampolines`, installs a breakpoint on `gdb_objc_trampolines_changed`, reads linked vtable regions, and answers whether a PC falls in a vtable dispatch block.
- `VTableRegion` parses remote vtable headers and descriptor arrays into code ranges and dispatch flags.
- `g_dispatch_functions` enumerates known `objc_msgSend*`, `objc_msgSendSuper*`, stret, fpret, fp2ret, fixup, and fixedup dispatch variants.
- `g_opt_dispatch_names` lists optimized/direct dispatch functions such as `objc_alloc`, `objc_retain`, and `objc_opt_respondsToSelector`.
- `m_msgSend_map` maps dispatch function addresses to `g_dispatch_functions` entries; `m_opt_dispatch_map` maps optimized dispatch addresses to table indexes.

## Control flow

Construction resolves runtime symbols for `class_getMethodImplementation`, optional stret lookup, `_objc_msgForward`, and `_objc_msgForward_stret`. It builds the lookup utility source, populates known dispatch-address maps from libobjc symbols, populates optimized dispatch maps, and initializes vtable region tracking.

`GetStepThroughDispatchPlan` is the main entry point. It reads the current PC, resolves the containing symbol, and first detects selector-specific stubs such as `objc_msgSend$selector` and `objc_msgSendClass$selector`. Those use a direct-dispatch step plan. Next it checks the known message-send map, then vtable regions. For recognized dispatch functions, it obtains ABI argument values, accounts for stret argument shifting, rejects nil receivers, derives the ISA/class address from ordinary object dispatch or `objc_super` structures, and checks the Objective-C method cache. Cache hits return a `ThreadPlanRunToAddress`. Cache misses build dispatch arguments and return an `AppleThreadPlanStepThroughObjCTrampoline`, which will run the injected lookup function and cache the result.

After normal dispatch checks, optimized dispatch functions produce an `AppleThreadPlanStepThroughDirectDispatch`. That plan steps out while placing temporary breakpoints on message-send dispatch functions, allowing LLDB to step through overridden methods reached indirectly by optimized runtime helpers.

`SetupDispatchFunction` lazily compiles the injected utility function under `m_impl_function_mutex`, creates a `FunctionCaller`, writes arguments into target memory, and returns the argument/result structure address. `RefreshTrampolines` is called from the vtable-changed breakpoint, extracts the new region address from ABI arguments, and refreshes vtable regions.

## Dependencies

The file depends on LLDB ABI, process, register, target, breakpoint, expression, utility-function, symbol, and logging infrastructure. It uses `ScratchTypeSystemClang` to create argument types for function callers. It integrates with `ObjCLanguageRuntime` for method-cache lookup and class-runtime identification, and with `AppleThreadPlanStepThroughObjCTrampoline` for the actual stepping plans.

## Integration points

The Apple Objective-C runtime owns or creates this handler when it needs step-through dispatch support. Thread plans call back into `SetupDispatchFunction`, `GetLookupImplementationFunctionCaller`, `FindDispatchFunction`, `ForEachDispatchFunction`, and `AddrIsMsgForward`. The method cache in `ObjCLanguageRuntime` is both consulted here and updated later by the step-through plan. Vtable breakpoints integrate with target breakpoint management and are removed by `AppleObjCVTables` destruction.

## Risks

Dispatch recognition depends on exact libobjc symbol names and remote vtable layouts. ABI argument extraction must match platform calling conventions, especially stret and `objc_msgSendSuper2`. Selector-specific stubs are detected by symbol-name prefixes, so new stub naming could be missed. The injected utility calls Objective-C runtime functions in the inferior, which requires safe function calls and can trigger initialization side effects. Vtable region parsing assumes descriptor consistency and contiguous code sizes. Internal breakpoints for direct dispatch can conflict with user breakpoints at the same site; the plan detects multi-constituent sites and returns control to the user.

## Test/build signals

Build coverage is through `lldbPluginAppleObjCRuntime`. Runtime signals include successful `thread step-in` through `objc_msgSend`, `objc_msgSendSuper`, stret dispatch, selector-specific dispatch stubs, optimized dispatch functions, and vtable trampolines. Logging under `LLDBLog::Step` should show dispatch recognition, cache hits, utility lookup use, and vtable region reads.
