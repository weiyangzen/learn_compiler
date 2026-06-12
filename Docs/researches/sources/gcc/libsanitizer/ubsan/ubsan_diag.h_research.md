# Research: sources/gcc/libsanitizer/ubsan/ubsan_diag.h

## Purpose
Declares the UBSan diagnostic model: locations, ranges, error types, formatted arguments, report options, and the scoped report guard used by handlers.

## Important APIs/Data Structures
- Key types: `Location`, `LocationKind`, `DiagLevel`, `Range`, `TypeName`, `ErrorType`, `Diag`, `ArgKind`, `Arg`, `ReportOptions`, and 2 more.
- Key APIs/symbols: `getCallerLocation`, `Location`, `Kind`, `getKind`, `isSourceLocation`, `isMemoryLocation`, `isSymbolizedStack`, `getSourceLocation`, `getMemoryLocation`, `getSymbolizedStack`, `Range`, `Start`, and 9 more.
- Key macros/constants: `UBSAN_DIAG_H`, `UBSAN_CHECK`, `GET_REPORT_OPTIONS`.

## Control Flow
The header sets up the structure of reporting rather than executing it. It defines how a handler describes an issue, what argument kinds can be interpolated into messages, and how callers package caller PC/BP into `ReportOptions`.

## Dependencies
Visible source dependencies: `"ubsan_value.h"`, `"sanitizer_common/sanitizer_stacktrace.h"`, `"sanitizer_common/sanitizer_symbolizer.h"`, `"ubsan_checks.inc"`. Important compile/runtime gates: `UBSAN_DIAG_H`, `UBSAN_CHECK`.

## Integration Points
Every handler and monitor-facing reporting path depends on these types. The `ErrorType` enum is generated from `ubsan_checks.inc`, which keeps diagnostics aligned with the runtime’s master check list.

## Risks
This is a contract-heavy header: if the enum, argument capacity, or location semantics drift from the implementation, handlers may print malformed diagnostics or suppress the wrong issues. The low fixed maxima for args and ranges are intentional but easy to exceed if future diagnostics grow without care.

## Test/Build Signals
Compile-time agreement between handlers, diagnostics, and monitor code is the main signal. Runtime validation comes from complex diagnostics that exercise every location kind and argument type.
