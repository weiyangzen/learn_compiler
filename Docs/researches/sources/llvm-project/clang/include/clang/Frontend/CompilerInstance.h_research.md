# Research: sources/llvm-project/clang/include/clang/Frontend/CompilerInstance.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/CompilerInstance.h`
- Purpose: central ownership/orchestration object for one frontend compilation, spanning invocation/options, diagnostics, VFS/files, preprocessing, AST, sema, modules, outputs, timers, and plugin state.
- Important symbols/configuration: stores `CompilerInvocation`, `DiagnosticsEngine`, `TargetInfo`, `FileManager`, `SourceManager`, `Preprocessor`, `ASTContext`, `Sema`, `ASTReader`, module caches/collectors, output tracking, and `FrontendAction` support hooks. Public factory/setup methods (`createDiagnostics`, `createVirtualFileSystem`, `createPreprocessor`, `createASTContext`, `createSema`, `createOutputFile*`, `InitializeSourceManager`, `cloneForModuleCompile`, `loadModule`) define the frontend lifecycle.
- Dependencies/integration/risk/study notes: inherits `ModuleLoader`, so it is the bridge between parsing and module build/load; many members are optional and guarded only by `assert`, so call ordering is critical. Thread-safe module cloning is explicit via `ThreadSafeCloneConfig`; output cleanup and “resetAndLeak*” helpers show this class also supports tooling/test scenarios that intentionally outlive normal ownership rules.
