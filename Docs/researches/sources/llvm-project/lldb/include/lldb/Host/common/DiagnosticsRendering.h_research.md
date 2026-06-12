# Research: sources/llvm-project/lldb/include/lldb/Host/common/DiagnosticsRendering.h

## Purpose
Defines a host-side diagnostic detail model and rendering helpers for turning structured diagnostic data into user-facing command output.

## Important APIs and Data Structures
`DiagnosticDetail` stores optional `SourceLocation`, severity, message, rendered text, hidden/user-input flags, and command offsets. `RenderDiagnosticDetails` formats arrays of details into a `Stream`. `DiagnosticError` is an `llvm::ErrorInfo` subclass that exposes details as `Status` structured data through `GetAsStructuredData`.

## Control Flow
Diagnostic producers fill one or more `DiagnosticDetail` records, optionally wrap them in a `DiagnosticError`, and command/error-reporting paths serialize or render them. Inline rendering uses command offsets and source locations to point back to user input or source files.

## Dependencies
Depends on LLDB `Status`, `Stream`, `StructuredData`, `FileSpec`, severity enums, and LLVM `WithColor`/`ArrayRef` support.

## Integration Points
Connects parser, command, and script diagnostics with the command return object and structured error path, allowing the same diagnostic to be displayed and consumed programmatically.

## Risks
Offset accounting, color/ASCII selection, and hidden diagnostics can regress user-visible error quality. Consumers must preserve backing strings and avoid dropping structured details when converting through `Status`.

## Test/Build Signals
Signals include interpreter/parser tests that check diagnostic text, color/ASCII rendering tests, and any API tests that inspect structured error data.
