# Research: sources/llvm-project/flang/lib/Frontend/TextDiagnosticPrinter.cpp

## Purpose
This file implements the immediate text diagnostic printer used by Flang for diagnostics that do not carry supported source locations. It formats Clang diagnostics, appends remark/warning option metadata, reconstructs locations for backend optimization remarks, and writes severity plus message text to a raw stream.

## Important APIs/Data Structures
`TextDiagnosticPrinter` stores an output stream and `clang::DiagnosticOptions`. `HandleDiagnostic()` is the main consumer callback. `printRemarkOption()` appends `[-Rgroup]`, `[-Rgroup=value]`, or warning-option text depending on diagnostic level and option metadata. `printLocForRemarks()` parses backend remark messages encoded as `location;;absolute-path;;message` and prints a preferred path prefix before the severity label.

## Control Flow
Handling first updates base diagnostic counts, formats the diagnostic into a string, appends option metadata, emits an optional printer prefix, asserts that the diagnostic has no valid Clang source location, derives any special backend remark location prefix, then calls `TextDiagnostic::printDiagnosticLevel()` and `TextDiagnostic::printDiagnosticMessage()`. The stream is flushed after each diagnostic.

## Dependencies
The file depends on `TextDiagnosticPrinter.h`, shared `TextDiagnostic` formatting, Clang diagnostic options, LLVM string/vector/path helpers, error handling, and raw streams.

## Integration Points
`BackendRemarkConsumer` in `FrontendActions.cpp` deliberately encodes optimization remark location and absolute path into the diagnostic message so this printer can display file/line/column information without Clang `SourceManager`. The printer is the terminal sink for diagnostics emitted through Flang's Clang diagnostics engine when source locations are not supported.

## Risks
The implementation asserts on valid source locations, so it cannot be used as a general Clang-style source diagnostic renderer. The backend remark location protocol is string-delimiter based and depends on exactly two `;;` separators before the message. Path reconstruction uses `relative_path`, `remove_filename`, and separator appending, so unusual paths need coverage. Remark option printing also handles unknown-warning-option cases, making level-dependent formatting important.

## Test/Build Signals
Tests should cover warning, error, note, fatal, and remark printing; color and non-color output; prefixes; `-R` option suffixes; backend optimization remarks with encoded locations; malformed messages without delimiters; and unsupported source-location assertions in debug builds. Build signals include Clang diagnostic option APIs and LLVM path behavior.
