# Research: sources/llvm-project/clang/lib/Frontend/TextDiagnosticBuffer.cpp

Source group: `group-004920-c5b1d44ce371`
Grouped report: `Docs/researches/groups/group-004920-c5b1d44ce371_research.md`

## `sources/llvm-project/clang/lib/Frontend/TextDiagnosticBuffer.cpp`
Purpose: captures diagnostics as formatted text instead of printing them immediately. Important symbols are `HandleDiagnostic()` storing per-level vectors plus the `All` ordering vector, and `FlushDiagnostics()` replaying them through custom `%0` diagnostics. Dependencies are only `Diagnostic`/`DiagnosticConsumer` plus LLVM containers; integration role is as a staging buffer, notably for `VerifyDiagnosticConsumer`. Risks/study notes: replay preserves level ordering but not original structured metadata like ranges/fix-its, and `Fatal` is grouped with `Error`.
