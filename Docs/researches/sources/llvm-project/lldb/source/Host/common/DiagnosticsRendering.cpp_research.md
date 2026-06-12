# Research: sources/llvm-project/lldb/source/Host/common/DiagnosticsRendering.cpp

## Purpose

`DiagnosticsRendering.cpp` serializes and renders structured diagnostics for LLDB, especially expression diagnostics with inline source-location indicators. It supports colored severity labels, Unicode or ASCII marker graphics, hidden diagnostics, and structured-data output.

## Important APIs and Data Structures

- `DiagnosticError::GetErrorType()` reports expression error type.
- `Serialize()` converts an array of `DiagnosticDetail` objects into versioned `StructuredData` with severity, message, rendered text, and optional source location fields.
- `RenderDiagnosticDetails()` prints diagnostics to an LLDB `Stream`, optionally underlining positions relative to a command offset.
- Internal `PrintSeverity()` emits colored `error:`, `warning:`, or `note:` prefixes.

## Control Flow

Serialization builds a dictionary with version `1` and a `details` array. Rendering without a command offset prints each pre-rendered diagnostic with severity. Rendering with an offset partitions diagnostics into inline user-input diagnostics, other diagnostics, and hidden diagnostics. Inline diagnostics are sorted by line and column, caret/underline markers are printed below the command, equal-column groups are reversed for readable stacking, connector lines lead to severity/message text, other diagnostics are printed afterward, and hidden diagnostics are printed only if nothing else was displayed.

## Dependencies

The file depends on `DiagnosticsRendering.h`, `Terminal::SupportsUnicode()`, LLDB `Stream`, `StructuredData`, `Severity`, LLVM `WithColor`, stable sorting, and standard vector/string/tuple algorithms.

## Integration Points

Expression parsing and command handling can package diagnostics as `DiagnosticDetail` values, render them for terminal users, or serialize them for API clients. The rendering path integrates with terminal Unicode capability and LLDB's stream/color abstraction.

## Risks

Column arithmetic is one-based and assumes diagnostic locations refer to the same command line offset. Multiline or wide-character user input may not align perfectly with byte-oriented column values. Hidden diagnostics are suppressed unless no visible diagnostics were printed, so callers must classify diagnostics carefully. Unicode marker output depends on terminal capability detection and `force_ascii`.

## Test/Build Signals

Build signals include successful host common compilation with structured data, stream, and terminal APIs. Runtime signals include diagnostics rendered with and without inline offsets, Unicode and forced-ASCII modes, colorized severities, overlapping same-column diagnostics, hidden diagnostics fallback, and serialized detail payloads consumed by tests or API clients.
