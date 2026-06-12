# Research: sources/llvm-project/lldb/source/Interpreter/CommandReturnObject.cpp

## Purpose
This file implements `CommandReturnObject`, LLDB's container for command output, diagnostics, status, and command-execution metadata. It centralizes formatting of messages, warnings, notes, errors, diagnostics, and success/failure state.

## Important APIs/Data Structures
Key APIs include `AppendMessage`, `AppendNote`, `AppendWarning`, `AppendError`, `AppendErrorWithFormat`, `SetError(Status)`, `SetError(llvm::Error)`, `GetErrorString`, `GetErrorData`, `GetInlineDiagnosticString`, `SetStatus`, `Succeeded`, `HasResult`, and `Clear`. The object owns output/error stream wrappers, a `ReturnStatus`, diagnostic detail storage, and flags such as interactive mode and process-state-change tracking.

## Control Flow
Appending an error sets status to `eReturnStatusFailed` and writes a colored `error:` prefix. Notes and warnings validate that callers did not already include diagnostic prefixes or trailing punctuation/newlines. `SetError(llvm::Error)` extracts `DiagnosticError` details separately, then appends any remaining error text. Error retrieval optionally renders structured diagnostics before returning the accumulated error stream.

## Dependencies
The implementation uses `DiagnosticsRendering`, `Status`, `StreamString`, LLVM `WithColor`, LLDB `StructuredData`, and stream multiplexing from the class declaration.

## Integration Points
All command execution paths in `CommandObject` and `CommandInterpreter` rely on this object to decide whether a command succeeded, whether output should be printed, and how errors flow through IO handlers, transcripts, telemetry, and scripted command APIs.

## Risks
Diagnostic validation is assert-based for preconditions, so release builds trim bad strings but may not catch all duplicated formatting during development. `AppendError` currently bypasses `validate_diagnostic` for compiler-style diagnostics, so formatting rules differ between errors and warnings/notes. Callers must set a final status; missing status can trigger assertions in command execution wrappers.

## Test/Build Signals
Tests should cover status transitions, newline normalization, color-enabled/disabled rendering, structured diagnostic serialization, and inline diagnostics. Build signals include dependencies on `DiagnosticsRendering` and `DiagnosticError` support.
