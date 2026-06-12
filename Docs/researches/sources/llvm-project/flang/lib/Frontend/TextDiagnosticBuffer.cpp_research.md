# Research: sources/llvm-project/flang/lib/Frontend/TextDiagnosticBuffer.cpp

## Purpose
This file implements a buffering diagnostic consumer for Flang. It records diagnostics by level, preserves their original emission order, appends warning option text where available, and can later flush the buffered messages into a `clang::DiagnosticsEngine`.

## Important APIs/Data Structures
`TextDiagnosticBuffer::HandleDiagnostic()` receives each diagnostic, formats it into text, records an `(level, index)` entry in `all`, and stores the message/location pair in `notes`, `warnings`, `remarks`, or `errors`. `flushDiagnostics()` replays `all` into another diagnostics engine using custom `%0` diagnostics. The helper `printWarningOption()` appends `[-Wgroup]` or `[-Wgroup=value]` for warnings with associated diagnostic options.

## Control Flow
Handling first delegates to `DiagnosticConsumer::HandleDiagnostic()` so warning/error counts are maintained. The diagnostic is formatted into a small string, warning option text is appended when applicable, and then it is bucketed by severity. Flushing iterates the preserved order vector and reports each stored string at its original severity through the target diagnostics engine.

## Dependencies
The implementation depends on `TextDiagnosticBuffer.h`, Clang diagnostics, LLVM small strings, error handling, and raw streams.

## Integration Points
This consumer is useful when diagnostics must be collected before the final diagnostic engine/client is ready or when early diagnostics need to be replayed after setup. It complements `TextDiagnosticPrinter`, which writes diagnostics immediately.

## Risks
Locations are stored but not replayed as source locations; `flushDiagnostics()` emits custom diagnostics containing only formatted text. Errors and fatal diagnostics share the `errors` bucket, preserving level separately only in `all`. Unsupported diagnostic levels are unreachable. Warning option rendering is limited to warning level, not remarks.

## Test/Build Signals
Tests should verify ordering across mixed notes, warnings, remarks, errors, and fatals; warning option suffixes; diagnostic count preservation during buffering; and replay into a diagnostics engine. Build signals include Clang diagnostic consumer and diagnostic ID APIs.
