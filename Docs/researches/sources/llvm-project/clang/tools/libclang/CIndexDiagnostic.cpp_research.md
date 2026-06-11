# Research: sources/llvm-project/clang/tools/libclang/CIndexDiagnostic.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexDiagnostic.cpp`
- Purpose: implements diagnostic retrieval/formatting for libclang translation units and code-completion results.
- Important symbols: `CXDiagnosticSetImpl`, `CXDiagnosticCustomNoteImpl`, `CXDiagnosticRenderer`, `cxdiag::lazyCreateDiags`, `clang_formatDiagnostic`, and the `clang_getDiagnostic*` / `clang_getChildDiagnostics` family.
- Dependencies: `ASTUnit` stored diagnostics, `DiagnosticNoteRenderer`, `StoredDiagnostic`, `LangOptions`, `cxloc` translation helpers, `CXString` creation helpers.
- Integration role: lazily materializes libclang-owned diagnostic trees from Clang stored diagnostics and preserves note nesting by switching `CurrentSet` during rendering.
- Risks: TU diagnostic cache can become stale after later AST-triggered errors, so `lazyCreateDiags(..., checkIfChanged=true)` must detect count mismatches; ownership is split between TU-managed sets and externally managed sets; formatting path depends on many nullable subqueries.
- Study notes: `emitDiagnosticMessage` handles non-stored notes by synthesizing `CustomNoteDiagnosticKind`; `clang_disposeDiagnostic` is intentionally a no-op because set ownership dominates individual diagnostics.
