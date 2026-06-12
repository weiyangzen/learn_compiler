# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/UBSan/InstrumentationRuntimeUBSan.h

## Purpose
This header declares LLDB's UndefinedBehaviorSanitizer instrumentation runtime plugin class. It provides the public plugin lifecycle and extended stop-info API plus the private runtime detection, activation, breakpoint callback, and report retrieval hooks used by the implementation.

## Important APIs and Data Structures
`InstrumentationRuntimeUBSan` derives from `lldb_private::InstrumentationRuntime`. Public members include the destructor, `CreateInstance`, `Initialize`, `Terminate`, `GetPluginNameStatic`, `GetTypeStatic`, `GetPluginName`, `GetType`, and `GetBacktracesFromExtendedStopInfo`. Private members include the constructor, `GetPatternForRuntimeLibrary`, `CheckIfRuntimeIsValid`, `Activate`, `Deactivate`, `NotifyBreakpointHit`, and `RetrieveReportData`.

The key exchanged data types are `StructuredData::ObjectSP` for report payloads, `ExecutionContextRef` for expression context, `lldb::ModuleSP` for runtime validation, and `lldb::ThreadCollectionSP` for reconstructed report backtraces.

## Control flow
Instances are constructed only through `CreateInstance`, preserving ownership under `InstrumentationRuntimeSP`. The inherited instrumentation runtime framework calls the private virtual methods to identify matching modules and activate the plugin. The breakpoint callback is static so LLDB can store it as a C-style callback with a baton pointing back to the instance.

## Dependencies
The header includes `lldb/Target/InstrumentationRuntime.h`, `lldb/Target/ABI.h`, `lldb/Utility/StructuredData.h`, and LLDB private declarations. It depends on LLDB target, breakpoint callback, module, execution context, and structured-data types.

## Integration points
This class plugs into LLDB's sanitizer runtime discovery and stop-info presentation. `GetBacktracesFromExtendedStopInfo` is the interface that allows extended sanitizer report data to appear as thread-like backtraces after a stop.

## Risks
The header encodes the UBSan plugin's narrow surface but leaves the structured report schema implicit in the `.cpp` file. Consumers of `GetBacktracesFromExtendedStopInfo` rely on the implementation to check `instrumentation_class` before interpreting data. `GetType` is declared `virtual` without `override`, matching the TSan header style but reducing compiler checking.

## Test/Build Signals
Build validation comes from compiling the implementation against this declaration and overriding the expected `InstrumentationRuntime` methods. Runtime tests should confirm plugin registration, runtime matching, breakpoint activation/deactivation, and extended stop-info backtrace generation for UBSan reports.
