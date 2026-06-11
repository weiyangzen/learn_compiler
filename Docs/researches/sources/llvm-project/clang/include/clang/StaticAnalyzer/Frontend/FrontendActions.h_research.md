# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/FrontendActions.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Frontend/FrontendActions.h`
- Defines analyzer frontend actions: `AnalysisAction` for normal analyzer AST consumption, and `ParseModelFileAction` for parsing external model files against an existing TU context.
- `ParseModelFileAction` stores parsed function bodies in `llvm::StringMap<Stmt*>` and reports `isModelParsingAction() = true`, signaling special frontend handling.
- Risk/study note: model files are explicitly not standalone; they depend on reused AST/type context from the main translation unit.
