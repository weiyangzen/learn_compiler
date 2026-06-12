# Research: sources/gcc/libsanitizer/ubsan/ubsan_diag.cpp

## Purpose
Implements UBSan diagnostic rendering, suppression lookup, stack-trace printing, memory-snippet rendering, and high-level report lifetime management.

## Important APIs/Data Structures
- Key types: `Decorator`.
- Key APIs/symbols: `ubsan_GetStackTrace`, `MaybePrintStackTrace`, `ConvertTypeToString`, `ConvertTypeToFlagName`, `MaybeReportErrorSummary`, `Decorator`, `Highlight`, `Note`, `getSymbolizedLocation`, `RenderHex`, `RenderLocation`, `RenderText`, and 12 more.
- Key macros/constants: `UBSAN_CHECK`.

## Control Flow
Handlers build temporary `Diag` objects whose destructor formats the final message, registers monitor-visible report state, and prints notes or memory snippets. `ScopedReport` then handles stack traces, summaries, module maps, and fatal termination policy after the textual diagnostic has been emitted.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"ubsan_diag.h"`, `"ubsan_init.h"`, `"ubsan_flags.h"`, `"ubsan_monitor.h"`, `"sanitizer_common/sanitizer_placement_new.h"`, `"sanitizer_common/sanitizer_report_decorator.h"`, `"sanitizer_common/sanitizer_stacktrace.h"`, `"sanitizer_common/sanitizer_stacktrace_printer.h"`, `"sanitizer_common/sanitizer_suppressions.h"`, `"sanitizer_common/sanitizer_symbolizer.h"`, `<stdio.h>`, and 1 more. Important compile/runtime gates: `CAN_SANITIZE_UB`, `UBSAN_CHECK`, `SANITIZER_WINDOWS`.

## Integration Points
This file is the hub between runtime handlers, flags, initialization, the monitor hooks, the shared symbolizer, and common suppression machinery. The X-macro-driven error-type conversions also tie it directly to `ubsan_checks.inc`.

## Risks
A large share of user experience lives here, so incorrect formatting or suppression behavior can make UBSan unusable even when detection is correct. It also has to be careful with stack unwinding and symbolization because UBSan can run standalone or inside another sanitizer runtime.

## Test/Build Signals
Signals include compilation against the shared symbolizer/stacktrace APIs and runtime checks for readable diagnostics, suppression-file behavior, optional stack traces, and monitor integration.
