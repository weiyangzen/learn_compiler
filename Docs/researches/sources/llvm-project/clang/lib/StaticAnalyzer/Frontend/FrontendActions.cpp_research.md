# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/FrontendActions.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/FrontendActions.cpp`
Purpose: minimal frontend actions wiring analysis and model-file parsing to AST consumers. Important symbols: `AnalysisAction::CreateASTConsumer`, `ParseModelFileAction`, and its `CreateASTConsumer`. Dependencies/integration: bridges `CompilerInstance` to `CreateAnalysisConsumer` and `ModelConsumer`; used by normal analysis runs and model injection. Study notes: logic is intentionally thin; actual behavior lives in `AnalysisConsumer` and `ModelConsumer`.
