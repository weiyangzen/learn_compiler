# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTBundleLoader.h

## Purpose
This header declares the helper class that turns an Intel PT trace bundle description into LLDB targets and a `TraceIntelPT` postmortem trace.

## Important APIs/data structures
`TraceIntelPTBundleLoader` exposes a constructor, static `GetSchema`, and `Load`. Its nested `ParsedProcess` groups a `TargetSP` with the `ThreadPostMortemTraceSP` objects created for that target. Private methods cover path normalization, JSON error creation, process/thread/module/kernel parsing, thread augmentation from context switches, and final trace construction.

## Control flow
The declared workflow is parse JSON, normalize paths, optionally augment thread definitions from per-CPU context-switch data, create empty trace processes and modules, then build the trace instance from parsed processes. The loader owns references to the debugger, the source JSON value, and the bundle directory string.

## Dependencies
The header depends on common postmortem trace support, Intel PT JSON structs, LLDB `Debugger`, `Target`, `Process`, `FileSpec`, and LLVM JSON/error types.

## Integration points
This class is used by the `TraceIntelPT` plugin factory and is the boundary between external bundle schema and LLDB's in-memory postmortem process model.

## Risks
Because the constructor stores the JSON value by reference, callers must keep the JSON alive during loading. Relative path behavior is centralized here, so saver and loader conventions must remain aligned. Private method ordering is important for cleanup and augmentation semantics.

## Test/build signals
Compile checks should ensure the loader sees JSON and postmortem thread definitions. Functional tests should exercise `Load` on bundles with modules, CPU traces, context switches, and kernel sections.
