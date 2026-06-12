# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/MainThreadChecker/InstrumentationRuntimeMainThreadChecker.h

## Purpose
This header declares the MainThreadChecker instrumentation runtime plugin class.

## Important APIs/data structures
`InstrumentationRuntimeMainThreadChecker` derives from `lldb_private::InstrumentationRuntime`. Public methods cover creation, lifecycle, plugin name, runtime type, and `GetBacktracesFromExtendedStopInfo`. Private methods cover runtime library matching, validation, activation/deactivation, breakpoint callback, and report-data retrieval.

## Control flow
LLDB creates plugin instances via `CreateInstance`, activates them when the runtime module is detected, and later asks `GetBacktracesFromExtendedStopInfo` to materialize report traces into thread collections.

## Dependencies
The header depends on LLDB ABI, instrumentation runtime, structured data, and private LLDB declarations.

## Integration points
It is the interface between LLDB's generic instrumentation runtime framework and the MainThreadChecker implementation. The extended stop-info API is a key integration point for UI/client backtrace display.

## Risks
`GetType` is virtual but not marked `override`. The private constructor enforces factory creation but makes direct stack allocation impossible for tests unless they go through the plugin path.

## Test/build signals
Compilation validates base-class compatibility. Runtime tests should check the plugin type and extended stop-info backtrace API.
