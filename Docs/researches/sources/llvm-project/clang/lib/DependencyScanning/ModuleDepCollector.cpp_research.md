# Research: sources/llvm-project/clang/lib/DependencyScanning/ModuleDepCollector.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DependencyScanning/ModuleDepCollector.cpp`
- Purpose: Collects file/module/prebuilt-module dependencies during preprocessing and AST/module traversal, then synthesizes explicit module build invocations.
- Important symbols/config: `PrebuiltModuleASTAttrs::updateDependentsNotInStableDirs`, `optimizeHeaderSearchOpts`, `optimizeDiagnosticOpts`, `resetBenignCodeGenOptions`, `isPathInStableDir`, `areOptionsInStableDir`, `makeCommonInvocationForModuleBuild`, `ModuleDepCollector::{run,handleTopLevelModule,addAllModuleDeps,applyDiscoveredDependencies,associateWithContextHash}`. Context hashing uses truncated BLAKE3 over compiler version, serialization version, CWD, cc1 args, module deps, and eager-load mode.
- Dependencies: Preprocessor callbacks, `ASTReader`, `ModuleMap`, `DependencyActionController`, `DependencyScanningService`, LLVM hashing and container utilities.
- Integration role: This is the semantic heart of scanning. It observes textual includes and module imports, resolves module graphs, prunes irrelevant options, computes module-specific context hashes, and produces explicit command lines plus dependency payloads for consumers.
- Risks: Several optimizations are intentionally opinionated: pruning header search/VFS state can `report_fatal_error` on inconsistent module metadata; ignoring CWD is conditional and only safe when all visited paths are absolute; prebuilt-module stability is inferred transitively and can disable reuse if any contributing input escapes stable directories.
- Study notes: Read `run()`, then `handleTopLevelModule()`, then the context-hash path. This file explains most of the scanner’s output format and its deduplication behavior.
