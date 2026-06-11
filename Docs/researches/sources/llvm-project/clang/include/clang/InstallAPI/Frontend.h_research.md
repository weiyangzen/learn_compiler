# Research: sources/llvm-project/clang/include/clang/InstallAPI/Frontend.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/Frontend.h`
- Purpose: top-level InstallAPI frontend wiring.
- Important symbols: `createInputBuffer()` produces a synthetic header aggregate buffer; `InstallAPIAction` is an `ASTFrontendAction` that begins diagnostics, registers source managers with the verifier, and creates an `InstallAPIVisitor`.
- Integration/risk/study notes: this is the bridge from generic frontend execution into InstallAPI-specific AST collection. It explicitly reaches into the diagnostic client lifecycle, so tooling around it must keep diagnostics initialized correctly.
