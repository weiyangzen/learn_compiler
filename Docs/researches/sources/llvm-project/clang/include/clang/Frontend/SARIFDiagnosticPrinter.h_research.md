# Research: sources/llvm-project/clang/include/clang/Frontend/SARIFDiagnosticPrinter.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/SARIFDiagnosticPrinter.h`
- Purpose: `DiagnosticConsumer` wrapper that owns a `SARIFDiagnostic` renderer and document writer.
- Important symbols/configuration: `setPrefix()`, `setSarifWriter()`, `hasSarifWriter()`, `getSarifWriter()`, and the standard `BeginSourceFile`/`EndSourceFile`/`HandleDiagnostic` lifecycle.
- Integration/risk/study notes: separates per-diagnostic rendering from document ownership/finalization. The header shows explicit non-copyability/non-movability, which is sensible because it owns output-stateful SARIF generation.
