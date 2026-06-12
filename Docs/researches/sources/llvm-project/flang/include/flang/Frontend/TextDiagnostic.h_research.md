# Research: sources/llvm-project/flang/include/flang/Frontend/TextDiagnostic.h

## Purpose
This header declares a trimmed text diagnostic formatter for Flang diagnostics, based conceptually on Clang's text diagnostics. It currently focuses on simple diagnostics without source-location rendering.

## Important APIs/Data Structures
`TextDiagnostic` exposes static helpers `printDiagnosticLevel()` and `printDiagnosticMessage()` to render severity and message text to an LLVM stream with optional colors. The class itself has trivial constructor/destructor declarations.

## Control Flow
Diagnostic consumers format diagnostics by calling the static helpers with a diagnostic level, supplemental-note status, message text, and color flag. Source caret rendering and fix-it handling are intentionally not part of this interface.

## Dependencies
The file depends on Clang `Diagnostic` for diagnostic levels and LLVM intrusive ref-count declarations. It writes to `llvm::raw_ostream`.

## Integration Points
`TextDiagnosticPrinter` uses this formatting utility when handling diagnostics. `CompilerInstance::createDiagnostics()` can attach diagnostic consumers that rely on this class for user-facing output.

## Risks
The formatter explicitly lacks complex location, macro backtrace, caret, and fix-it support. Expanding it must remain compatible with Clang diagnostic level semantics and color options.

## Test/Build Signals
Diagnostic tests should verify severity labels, color toggling, supplemental note formatting, and driver error output. Build signals include compatibility with Clang diagnostic level APIs.
