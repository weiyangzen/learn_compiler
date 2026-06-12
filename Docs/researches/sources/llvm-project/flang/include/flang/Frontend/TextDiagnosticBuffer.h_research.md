# Research: sources/llvm-project/flang/include/flang/Frontend/TextDiagnosticBuffer.h

## Purpose
This header declares a diagnostic consumer that buffers diagnostics instead of printing them immediately. It is useful when diagnostics must be replayed later into another diagnostics engine.

## Important APIs/Data Structures
`TextDiagnosticBuffer` derives from `clang::DiagnosticConsumer`. It stores separate lists for errors, warnings, remarks, and notes, plus an `all` vector preserving generation order by diagnostic level and index. `HandleDiagnostic()` records diagnostics, and `flushDiagnostics()` re-emits them.

## Control Flow
When the diagnostics engine emits a diagnostic, `HandleDiagnostic()` captures its location and formatted text into the appropriate list and records order metadata. Later, `flushDiagnostics()` sends the buffered messages to a target diagnostics engine in recorded order.

## Dependencies
The header depends on Clang diagnostics and source locations, plus STL string/vector/pair. It does not depend on Flang parser or source manager types.

## Integration Points
`CompilerInstance::createDiagnostics()` can install this consumer when delayed diagnostic reporting is needed. It complements `TextDiagnosticPrinter`, which prints immediately.

## Risks
Pretty-printing is explicitly unsupported; buffered diagnostics store text and source locations but not richer diagnostic state such as fix-its. Order preservation relies on correct indexing into per-level lists.

## Test/Build Signals
Tests should verify errors, warnings, remarks, and notes are buffered and flushed in generation order. Diagnostic replay should preserve levels and messages without losing notes.
