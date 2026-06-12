# Research: sources/llvm-project/flang/lib/Frontend/TextDiagnostic.cpp

## Purpose
This file implements shared text diagnostic formatting primitives for Flang diagnostic consumers. It prints diagnostic severity labels and primary/supplemental diagnostic messages with optional terminal colors.

## Important APIs/Data Structures
`TextDiagnostic::printDiagnosticLevel()` prints a `clang::DiagnosticsEngine::Level` as `note`, `remark`, `warning`, `error`, or `fatal error`. `TextDiagnostic::printDiagnosticMessage()` prints the formatted diagnostic text and newline. The file defines static LLVM raw stream color constants for note, remark, warning, error, fatal, and saved color/bold state.

## Control Flow
When color is enabled, `printDiagnosticLevel()` switches the stream to the severity color in bold, prints the label and colon, then resets color. It treats ignored diagnostics as unreachable. `printDiagnosticMessage()` bolds non-supplemental primary messages when colors are enabled, writes the message, resets color, and terminates the line.

## Dependencies
The implementation depends on `TextDiagnostic.h`, Clang diagnostic option/level definitions, and LLVM raw stream color support.

## Integration Points
`TextDiagnosticPrinter.cpp` calls these routines after rendering a `clang::Diagnostic` into a string and optionally prefixing remark locations. Other Flang diagnostic consumers can reuse the same severity/message formatting to keep terminal output consistent.

## Risks
The color palette duplicates similar logic from Clang rather than sharing it, so severity color behavior can drift. Source ranges, caret diagnostics, and valid source locations are not handled here; callers must supply already-rendered text. `Ignored` is unreachable, so consumers must filter it before calling.

## Test/Build Signals
Tests should verify plain and colored severity labels, supplemental note formatting, primary message bolding, fatal labels, and no accidental color leakage after resets. Build signals include Clang diagnostic level enum changes and LLVM raw stream color API compatibility.
