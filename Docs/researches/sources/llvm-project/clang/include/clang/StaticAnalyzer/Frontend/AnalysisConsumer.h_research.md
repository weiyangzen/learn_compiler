# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/AnalysisConsumer.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/AnalysisConsumer.h`
- Frontend hook for running analyzer passes through an `ASTConsumer`; `AnalysisASTConsumer` extends `ASTConsumer` with analyzer-specific extension points.
- Key integration points are `AddDiagnosticConsumer` for `PathDiagnosticConsumer` outputs and `AddCheckerRegistrationFn` for statically linked non-tree checkers using plugin-style registration.
- `CreateAnalysisConsumer(CompilerInstance&)` is the construction entry point from the frontend layer into analyzer execution.
