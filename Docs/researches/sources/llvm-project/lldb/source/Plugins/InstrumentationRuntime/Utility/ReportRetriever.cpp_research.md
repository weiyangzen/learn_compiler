# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/Utility/ReportRetriever.cpp

## Purpose
This file implements a reusable AddressSanitizer report retriever for LLDB instrumentation runtime plugins. It evaluates ASan runtime APIs in the target process, builds structured report data, formats ASan issue identifiers into user-facing descriptions, handles report breakpoints, and creates internal breakpoints on sanitizer report symbols.

## Important APIs and Data Structures
The main class methods are `ReportRetriever::RetrieveReportData`, `FormatDescription`, `NotifyBreakpointHit`, and `SetupBreakpoint`. The target expression declares `__asan_report_present`, `__asan_get_report_pc`, `__asan_get_report_bp`, `__asan_get_report_sp`, `__asan_get_report_address`, `__asan_get_report_description`, `__asan_get_report_access_type`, and `__asan_get_report_access_size`. The expression returns a C struct with present flag, access metadata, saved register-like addresses, fault address, size, and description pointer.

The structured dictionary contains `instrumentation_class`, `stop_type`, `pc`, `bp`, `sp`, `address`, `access_type`, `access_size`, and `description`. `FormatDescription` maps many ASan codes, such as heap and stack buffer overflows, double free, bad free, pointer-pair errors, and deadly signals, into stable display strings.

## Control flow
`RetrieveReportData` selects the expression execution thread, finds its selected frame, configures expression options for C evaluation, optionally prefers a Darwin ASan runtime module via `GetPreferredAsanModule`, and evaluates the ASan expression. It rejects failed expressions and reports where `present != 1`. It then reads scalar fields from the returned value object and reads the description string from target memory.

`NotifyBreakpointHit` validates the process, skips expression-induced stops, retrieves the report, formats the stop description, attaches `InstrumentationRuntimeStopInfo` to the current thread, emits an async message, and returns true to stop the target. `SetupBreakpoint` resolves a code symbol in a runtime module and creates an internal software breakpoint at that symbol address.

## Dependencies
The file depends on LLDB process/thread/frame APIs, `UserExpression`, `EvaluateExpressionOptions`, `Debugger` warnings/output, `InstrumentationRuntimeStopInfo`, breakpoints, modules, symbols, structured data, value objects, and logging. It also depends on `Utility.h` for Darwin ASan module preference.

## Integration points
This helper is designed for sanitizer runtime plugins that need ASan-compatible report extraction. It integrates with target expression evaluation, sanitizer runtime symbols, stop-info creation, and internal breakpoint setup. `GetPreferredAsanModule` prevents expression symbol resolution from accidentally binding to OS-provided sanitizer libraries when a target-loaded compiler-rt ASan dylib is available.

## Risks
The expression assumes the ASan report API exists and is callable at the stop. The method reads strings and addresses from target memory without deep validation beyond expression success and the present flag. `SetupBreakpoint` creates the breakpoint but leaves callback configuration to the caller. The report schema is ASan-specific despite living in a generic utility directory.

## Test/Build Signals
Build signals include successful compilation into `lldbPluginInstrumentationRuntimeUtility`. Runtime tests should validate ASan report stops, all structured fields, stop descriptions for known and unknown ASan issue codes, preferred symbol context behavior on Darwin, and graceful failure when no report is present or expression evaluation fails.
