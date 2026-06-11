# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/TextDiagnostics.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/TextDiagnostics.cpp`
Purpose: implements a text-based `PathDiagnosticConsumer` that emits warnings/notes and optionally applies fix-its. Important symbols: local `TextDiagnostics` class, `FlushDiagnosticsImpl`, and the two factory functions `createTextPathDiagnosticConsumer` / `createTextMinimalPathDiagnosticConsumer`. Dependencies/integration: uses `DiagnosticsEngine`, `PathDiagnostic` pieces, `tooling::Replacements`, `Rewriter`, and `applyAllReplacements`; it is one frontend sink for analyzer reports selected by analyzer diagnostic mode. Risks/study notes: fix-its are accumulated separately from reporting and written back via `overwriteChangedFiles`; failures only print to stderr. Path-note emission differs between full and minimal modes, while extra `PathDiagnosticNotePiece`s are always emitted.
