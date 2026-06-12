# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/ASan/InstrumentationRuntimeASan.cpp

## Purpose
This file implements LLDB's AddressSanitizer instrumentation runtime plugin for the clang ASan dynamic runtime.

## Important APIs/data structures
`InstrumentationRuntimeASan` registers with `LLDB_PLUGIN_DEFINE` and `PluginManager::RegisterPlugin`. It identifies runtime modules with a regular expression for `libclang_rt.asan_(.*)_dynamic.dylib`, validates them by looking for `__asan_get_alloc_stack`, and uses `ReportRetriever` to set a breakpoint on `_ZN6__asanL7AsanDieEv`.

## Control flow
LLDB creates an instance for a process, then runtime-module matching calls `GetPatternForRuntimeLibrary` and `CheckIfRuntimeIsValid`. `Activate` sets an internal breakpoint at ASan's die/report path, attaches `NotifyBreakpointHit`, marks the breakpoint kind, and stores the breakpoint ID. The callback delegates report collection to `ReportRetriever`. `Deactivate` removes the breakpoint.

## Dependencies
The implementation depends on LLDB breakpoint, module, plugin, symbol, process, and regular-expression APIs plus `Plugins/InstrumentationRuntime/Utility/ReportRetriever.h`.

## Integration points
It integrates with LLDB's `InstrumentationRuntime` plugin manager under `eInstrumentationRuntimeTypeAddressSanitizer`, and with stop reporting through `ReportRetriever::NotifyBreakpointHit`.

## Risks
Runtime library matching is Darwin-dylib specific and the comment notes the suffix issue. Symbol names are private ABI details, so sanitizer runtime changes can break validation or breakpoint setup.

## Test/build signals
Build signals come from `lldbPluginInstrumentationRuntimeASan`. Runtime tests should load an ASan-instrumented process, verify runtime detection, breakpoint installation, callback invocation, and breakpoint cleanup on deactivate/destruction.
