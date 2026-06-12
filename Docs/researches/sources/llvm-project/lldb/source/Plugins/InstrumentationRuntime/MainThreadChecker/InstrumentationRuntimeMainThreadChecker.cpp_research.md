# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/MainThreadChecker/InstrumentationRuntimeMainThreadChecker.cpp

## Purpose
This file implements LLDB's MainThreadChecker instrumentation runtime plugin. It detects MainThreadChecker reports, captures report metadata, and exposes historical backtraces for the offending API use.

## Important APIs/data structures
`InstrumentationRuntimeMainThreadChecker` registers as an instrumentation runtime plugin. It matches `libMainThreadChecker.dylib`, validates `__main_thread_checker_on_report`, and builds `StructuredData::Dictionary` reports with `instrumentation_class`, API/class/selector names, description, thread ID, and a trace array. It uses `HistoryThread` for synthetic backtrace presentation.

## Control flow
`Activate` finds the report symbol in the runtime module, creates an internal address breakpoint, and installs `NotifyBreakpointHit`. The callback checks process/thread context and skips user-expression resumes. `RetrieveReportData` reads the first argument register named `arg1`, treats it as an API name C string, parses Objective-C `-[Class selector]` syntax, skips runtime frames, and records user frame PCs. `GetBacktracesFromExtendedStopInfo` rebuilds a `HistoryThread` from the trace.

## Dependencies
The implementation depends on LLDB breakpoint, module, plugin, symbol, target, thread, register, stop-info, structured data, and section load APIs plus the process utility `HistoryThread`.

## Integration points
It registers runtime type `eInstrumentationRuntimeTypeMainThreadChecker`, sets breakpoint kind `main-thread-checker-report`, creates `InstrumentationRuntimeStopInfo`, and exposes extended stop-info backtraces to LLDB clients.

## Risks
The report ABI assumes a register named `arg1` contains a pointer to a C string. Objective-C selector parsing is minimal and only handles strings beginning with `-[`. Missing register info, unreadable strings, absent runtime module, or runtime symbol changes cause silent false returns and process continuation.

## Test/build signals
Build coverage comes from the MainThreadChecker plugin target. Runtime tests should cover report detection, argument-string read failures, Objective-C API parsing, trace filtering of runtime frames, extended stop-info reconstruction, and breakpoint cleanup.
