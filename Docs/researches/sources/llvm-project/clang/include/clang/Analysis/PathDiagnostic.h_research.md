# Research: sources/llvm-project/clang/include/clang/Analysis/PathDiagnostic.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/PathDiagnostic.h`
- Purpose: declares the static analyzer’s path-diagnostic model: consumer options, consumer lifecycle, location abstraction, path-piece hierarchy, and the top-level `PathDiagnostic` object used to transport a bug path plus metadata.
- Important symbols: `PathDiagnosticConsumer` owns uniqued diagnostics via `llvm::FoldingSet`, exposes generation levels (`None`/`Minimal`/`Extensive`/`Everything`), and tracks emitted files through `FilesMade`; `PathDiagnosticLocation` normalizes `Stmt`/`Decl`/raw `SourceLocation` into a comparable location+range pair; `PathDiagnosticPiece` subclasses (`Event`, `Call`, `ControlFlow`, `Macro`, `Note`, `PopUp`) encode the rendered trace.
- Dependencies/integration: tightly coupled to AST (`Stmt`, `Decl`), CFG/exploded-graph concepts (`ProgramPoint`, `CallEnter`, `CallExitEnd`, `LocationContext`), `SourceManager`, and consumer backends like plist/HTML/SARIF. Risks/study notes: correctness depends on stable `Profile`/`FullProfile` semantics and valid source flattening across macros/files; cross-file support is opt-in per consumer, so multi-file traces are a compatibility boundary.
