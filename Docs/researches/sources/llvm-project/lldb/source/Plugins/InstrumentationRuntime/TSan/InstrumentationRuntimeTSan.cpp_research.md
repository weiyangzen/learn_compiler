# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/TSan/InstrumentationRuntimeTSan.cpp

## Purpose
This file implements LLDB's ThreadSanitizer instrumentation runtime plugin. It discovers a TSan runtime module, installs an internal breakpoint on `__tsan_on_report`, evaluates target-side TSan report APIs, converts the report into `StructuredData`, attaches it to the current thread's stop info, and exposes reconstructed history threads for the report's related stack traces.

## Important APIs and Data Structures
The plugin entry points are `CreateInstance`, `Initialize`, `Terminate`, `GetTypeStatic`, `Activate`, `Deactivate`, `NotifyBreakpointHit`, and `GetBacktracesFromExtendedStopInfo`. The target-side expression is split into `thread_sanitizer_retrieve_report_data_prefix` and `thread_sanitizer_retrieve_report_data_command`; it calls `__tsan_get_current_report`, `__tsan_get_report_data`, `__tsan_get_report_stack`, `__tsan_get_report_mop`, `__tsan_get_report_loc`, `__tsan_get_report_mutex`, `__tsan_get_report_thread`, and `__tsan_get_report_unique_tid`. The returned C struct is converted into dictionaries and arrays for `stacks`, `mops`, `locs`, `mutexes`, `threads`, and `unique_tids`.

The helper functions `CreateStackTrace`, `ConvertToStructuredArray`, `RetrieveString`, `GetRenumberedThreadIds`, and `Renumber` normalize target data into LLDB-owned objects. `HistoryThread` is used to represent stack traces that are not necessarily live threads. Report shaping helpers include `FormatDescription`, `GenerateSummary`, `GetMainRacyAddress`, `GetLocationDescription`, and `GetFirstNonInternalFramePc`.

## Control flow
Plugin registration maps the static plugin name `ThreadSanitizer` to the instrumentation runtime type `eInstrumentationRuntimeTypeThreadSanitizer`. `Activate` checks for the runtime symbol `__tsan_on_report`, resolves its load address, creates an internal software breakpoint, and installs `NotifyBreakpointHit` as the callback. When the breakpoint fires, the callback skips stops caused by user expressions, evaluates the report expression in C mode, and augments the report with human-readable description, stop description, summary, memory address, global location metadata, and an `all_addresses_are_same` flag.

`RetrieveReportData` evaluates the target expression on the selected frame with all threads available but breakpoints ignored. It caps report subarrays in the expression to `REPORT_ARRAY_SIZE`, reads C strings from target memory, renumbers TSan logical thread IDs into LLDB thread index IDs, and returns one structured dictionary. `GetBacktracesFromExtendedStopInfo` later consumes the dictionary and creates `HistoryThread` instances for every non-empty trace array.

## Dependencies
The file depends on LLDB breakpoint, process, target, module, symbol, expression evaluation, structured data, stop info, logging, and value object APIs. It includes `Plugins/Process/Utility/HistoryThread.h` for synthetic backtraces. It depends on the TSan runtime's report ABI and uses `dlsym` inside the expression to optionally call `__tsan_get_report_loc_object_type`.

## Integration points
The plugin integrates with `PluginManager` for lifecycle, `InstrumentationRuntime` for runtime detection and activation, `Target` for breakpoint creation and address resolution, `UserExpression` for target-side report retrieval, `InstrumentationRuntimeStopInfo` for stop reason storage, and `Process::GetExtendedThreadList` for retaining reconstructed history threads.

## Risks
The target expression assumes the TSan report ABI and a C expression parser are available in the stopped process. The in-expression `dlsym` path is explicitly marked as unsuitable for Windows. Report arrays are capped at four entries, so large reports are intentionally truncated. Many dictionary lookups assume expected keys exist after successful report retrieval. Symbol and declaration lookups for global locations are best effort and may produce incomplete summaries.

## Test/Build Signals
Build coverage comes from compiling this file into the TSan instrumentation runtime plugin and linking against LLDB core, expression, symbol, target, and value object libraries. Behavioral signals should include LLDB tests that run TSan-instrumented programs, stop on `__tsan_on_report`, verify `thread info -s` structured data, confirm history threads for mops/locations/mutexes/thread creation, and cover Darwin/Linux differences plus unknown report descriptions.
