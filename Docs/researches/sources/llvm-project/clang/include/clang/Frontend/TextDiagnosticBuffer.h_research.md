# Research: sources/llvm-project/clang/include/clang/Frontend/TextDiagnosticBuffer.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/TextDiagnosticBuffer.h`
- Purpose: buffering `DiagnosticConsumer` that stores rendered messages grouped by severity and in emission order.
- Important symbols: per-level vectors (`Errors`, `Warnings`, `Remarks`, `Notes`), `All` ordering index, `HandleDiagnostic()`, and `FlushDiagnostics()`.
- Integration/risk/study notes: useful for delayed replay or verification. Because it stores strings and source locations, not full `Diagnostic` objects, downstream consumers only get the textualized form plus original level/location.
