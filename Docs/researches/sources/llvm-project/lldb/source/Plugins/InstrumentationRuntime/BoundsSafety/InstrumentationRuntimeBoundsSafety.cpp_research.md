# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/BoundsSafety/InstrumentationRuntimeBoundsSafety.cpp

## Purpose
This file implements LLDB's BoundsSafety instrumentation runtime plugin. It detects clang BoundsSafety soft trap calls, installs breakpoints on them, and computes user-facing instrumentation stop information.

## Important APIs/data structures
The plugin class is `InstrumentationRuntimeBoundsSafety`. Local constants name `__bounds_safety_soft_trap` and `__bounds_safety_soft_trap_s`. `InstrumentationBoundsSafetyStopInfo` derives from `StopInfo` and computes a stop description plus suggested stack frame. `ComputedStopInfo` is a pair of optional description and optional frame index.

## Control flow
Runtime validation searches loaded modules for either soft trap symbol. `Activate` creates an internal function-name breakpoint for both trap functions and installs `NotifyBreakpointHit`. On hit, the callback verifies process/thread context, ignores user-expression resumes, and sets custom stop info. Stop-info computation prefers debug info via `clang::CodeGen::DemangleTrapReasonInDebugInfo`; without debug info it reads the first argument register for `__bounds_safety_soft_trap_s` when supported.

## Dependencies
The implementation depends on LLDB breakpoint, debugger warning, module, symbol, symbol-context, target, thread, register, section load, and stop-info APIs. It also depends on `HistoryThread` includes and `clang/CodeGen/ModuleBuilder.h` for trap reason demangling.

## Integration points
It registers as runtime type `eInstrumentationRuntimeTypeBoundsSafety`, matches all modules, creates target breakpoints by function name, and installs `InstrumentationBoundsSafetyStopInfo` on the current thread. It reports warnings through the debugger when precise trap reasons cannot be recovered.

## Risks
Stop reason quality depends on debug info, symbol naming, ABI argument-register conventions, and readable target memory. x86 without debug info is explicitly limited. The no-debug-info path has a suspicious `if (!stop_reason.empty())` check after initializing the fallback string, so it always appends the string argument when read. Breakpoint resolution failure triggers an assertion path.

## Test/build signals
Build coverage comes from the BoundsSafety plugin target and Clang CodeGen linkage. Runtime tests should cover both soft trap functions, with and without debug info, null reason pointers, unreadable reason pointers, architecture-specific argument access, user-expression suppression, breakpoint cleanup, and suggested stack-frame selection.
