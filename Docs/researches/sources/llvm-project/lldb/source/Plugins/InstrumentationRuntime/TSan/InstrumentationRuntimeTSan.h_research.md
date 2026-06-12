# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/TSan/InstrumentationRuntimeTSan.h

## Purpose
This header declares the ThreadSanitizer instrumentation runtime plugin class used by LLDB. It defines the plugin-facing contract for identifying TSan runtimes, activating and deactivating report breakpoints, retrieving report data, formatting report metadata, and exposing backtraces from extended stop information.

## Important APIs and Data Structures
`InstrumentationRuntimeTSan` derives from `lldb_private::InstrumentationRuntime`. Public APIs include the destructor, `CreateInstance`, `Initialize`, `Terminate`, `GetPluginNameStatic`, `GetTypeStatic`, `GetPluginName`, `GetType`, and `GetBacktracesFromExtendedStopInfo`. Private APIs include `GetPatternForRuntimeLibrary`, `CheckIfRuntimeIsValid`, `Activate`, `Deactivate`, `NotifyBreakpointHit`, `RetrieveReportData`, `FormatDescription`, `GenerateSummary`, `GetMainRacyAddress`, `GetLocationDescription`, and `GetFirstNonInternalFramePc`.

The class mostly passes data as `StructuredData::ObjectSP`, `lldb::ProcessSP`, `lldb::ModuleSP`, and `lldb::ThreadCollectionSP`. It uses `ExecutionContextRef` for report extraction and LLDB address/user ID types for memory and thread metadata.

## Control flow
The constructor is private and only reachable through `CreateInstance`, ensuring instances are owned as `InstrumentationRuntimeSP`. The plugin lifecycle is static: `Initialize` registers the plugin, `Terminate` unregisters it, and `GetTypeStatic` returns the TSan instrumentation runtime enum. Runtime activation is controlled by the inherited `InstrumentationRuntime` machinery, which calls the private pattern, validity, and activation methods.

## Dependencies
The header depends on `lldb/Target/InstrumentationRuntime.h`, `lldb/Target/ABI.h`, `lldb/Utility/StructuredData.h`, and LLDB private forward declarations. It references `RegularExpression`, `StoppointCallbackContext`, `ExecutionContextRef`, and LLDB smart pointer aliases through included LLDB headers.

## Integration points
This declaration integrates with LLDB's plugin manager and the instrumentation runtime framework. It also defines the callback signature needed by LLDB breakpoints and the extended stop-info hook consumed by thread information commands.

## Risks
The header exposes several report-processing helpers as private instance methods but still ties the implementation closely to the exact structured-data schema created in the `.cpp` file. Any schema change in report retrieval must be reflected in formatting and history-thread generation. `GetType` is marked `virtual` but not explicitly `override`, which is stylistically weaker than the other overrides.

## Test/Build Signals
Build signals are successful inclusion by the TSan runtime implementation and correct overriding of `InstrumentationRuntime` virtual APIs. Tests should indirectly validate this interface through plugin registration, runtime module matching, breakpoint activation, and `GetBacktracesFromExtendedStopInfo` behavior for TSan reports.
