# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/UBSan/InstrumentationRuntimeUBSan.cpp

## Purpose
This file implements LLDB's UndefinedBehaviorSanitizer instrumentation runtime plugin. It detects UBSan-capable sanitizer runtimes, installs an internal breakpoint on `__ubsan_on_report`, retrieves the current UBSan report through a target-side expression, and records structured stop information plus a reconstructed backtrace.

## Important APIs and Data Structures
The plugin APIs mirror LLDB instrumentation runtime conventions: `CreateInstance`, `Initialize`, `Terminate`, `GetTypeStatic`, `Activate`, `Deactivate`, `NotifyBreakpointHit`, and `GetBacktracesFromExtendedStopInfo`. The target-side expression declares and calls `__ubsan_get_current_report_data`, returning issue kind, message, filename, line, column, and memory address in a small C struct. `RetrieveUnsigned` and `RetrieveString` extract fields from the expression `ValueObject`.

The structured report dictionary contains `instrumentation_class`, `description`, `summary`, `filename`, `line`, `col`, `memory_address`, `tid`, and `trace`. `GetStopReasonDescription` converts UBSan issue identifiers into a readable stop string by capitalizing and replacing hyphens.

## Control flow
The plugin registers as `UndefinedBehaviorSanitizer` and reports type `eInstrumentationRuntimeTypeUndefinedBehaviorSanitizer`. `GetPatternForRuntimeLibrary` matches `libclang_rt.(a|t|ub)san_`, then `CheckIfRuntimeIsValid` verifies the `__ubsan_on_report` symbol. `Activate` resolves that code symbol, creates an internal breakpoint, sets the callback, records the breakpoint ID, and marks the runtime active.

When the breakpoint fires, `NotifyBreakpointHit` validates baton, process, and thread, ignores stops caused by user expressions, calls `RetrieveReportData`, and attaches `InstrumentationRuntimeStopInfo` to the stopped thread. `RetrieveReportData` evaluates the C expression and separately builds a trace by walking the current thread stack, skipping frames whose module is the runtime module. `GetBacktracesFromExtendedStopInfo` turns the saved trace into a `HistoryThread` named after the UBSan stop reason.

## Dependencies
The file depends on LLDB breakpoint, plugin manager, module, expression, process, target, thread, symbol, stop info, structured data, and value object APIs. It uses `HistoryThread` for reconstructed call stacks and `RegularExpression` for runtime library matching.

## Integration points
The main integration points are `PluginManager` registration, instrumentation runtime module detection, target breakpoint creation, `UserExpression::Evaluate`, `InstrumentationRuntimeStopInfo`, and `Process::GetExtendedThreadList`. It also shares design with ASan and TSan plugins; a comment notes common activation logic could be factored out.

## Risks
The report extraction depends on the availability and ABI of `__ubsan_get_current_report_data`. If expression evaluation fails or the selected frame is missing, LLDB only warns and produces no structured report. The runtime regex also matches ASan and TSan-style names because UBSan support may be folded into combined sanitizer libraries, so validity checking by symbol is essential. The trace filtering compares modules against the runtime module and may retain sanitizer-adjacent helper frames from other modules.

## Test/Build Signals
Build signals include successful compilation into the UBSan plugin target. Behavioral tests should exercise UBSan-instrumented programs, breakpoint setup on `__ubsan_on_report`, structured fields in `thread info -s`, stop reason formatting, memory address reporting, and reconstructed history-thread traces that omit runtime frames.
