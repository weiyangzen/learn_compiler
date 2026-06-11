# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/ModelInjector.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/ModelInjector.cpp`
Purpose: lazily locates, parses, and caches `.model` files to synthesize bodies for missing function/ObjC method definitions. Important symbols: constructor validation of `model-path`, `getBody` overloads, and `onBodySynthesis`, which creates a secondary `CompilerInstance`, reuses the original AST/PP/source machinery, runs `ParseModelFileAction`, then restores the main file ID. Dependencies/integration: implements `CodeInjector` for analyzer `AnalysisManager`/`BodyFarm` use; depends on `CompilerInstance`, VFS, diagnostics forwarding, crash recovery, and frontend actions. Risks/study notes: body lookup is name-based, not signature-based; shared resource reuse requires the new instance to “leak” managers intentionally, and `DisableFree` plus manual reset sequencing are correctness-sensitive. Missing files memoize as `nullptr`.
