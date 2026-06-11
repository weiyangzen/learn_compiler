# Research: sources/llvm-project/clang/lib/Frontend/SARIFDiagnosticPrinter.cpp

Source group: `group-004919-c973824737b9`
Grouped report: `Docs/researches/groups/group-004919-c973824737b9_research.md`

## `sources/llvm-project/clang/lib/Frontend/SARIFDiagnosticPrinter.cpp`
Purpose: SARIF-mode diagnostic consumer that wires Clang diagnostics into `SARIFDiagnostic` and emits the final SARIF JSON document.

Important symbols/configuration:
- `SARIFDiagnosticPrinter` owns `raw_ostream &OS`, `DiagnosticOptions &DiagOpts`, a `SarifDocumentWriter`, and per-file `SARIFDiagnostic`.
- `BeginSourceFile(...)` creates the renderer and opens a SARIF run with tool name `"clang"`.
- `EndSourceFile()` closes the run, serializes `Writer->createDocument()` via `llvm::json::Value`, pretty-prints it, flushes, and resets the renderer.
- `HandleDiagnostic(...)` formats the diagnostic message, updates base `DiagnosticConsumer` counters, and forwards source-backed diagnostics to `SARIFDiag->emitDiagnostic(...)`.

Dependencies and integration role:
- Sits at the frontend boundary: this is the `DiagnosticConsumer` used by Clang when SARIF output is requested.
- Delegates actual SARIF rule/result/location construction to `SARIFDiagnostic`; this file manages lifecycle and final serialization.

Risks:
- Diagnostics without valid source locations are currently skipped entirely.
- Strong assumptions are enforced with assertions: writer must exist, source manager must be available, SARIF renderer must be initialized.
- Output is only emitted at end-of-file; consumers expecting streaming SARIF results will not get them here.

Study notes:
- The separation is clean: printer handles session/document framing, `SARIFDiagnostic` handles per-diagnostic conversion.
