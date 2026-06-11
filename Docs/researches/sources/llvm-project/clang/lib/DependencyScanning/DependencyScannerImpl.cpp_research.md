# Research: sources/llvm-project/clang/lib/DependencyScanning/DependencyScannerImpl.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScannerImpl.cpp`
- Purpose: Core orchestration for dependency scanning. It sanitizes scan invocations, reuses scan results across chained `-cc1` jobs, discovers prebuilt module metadata, and optionally kicks off async implicit module builds before the main scan.
- Important symbols/config: `checkHeaderSearchPaths`, `PrebuiltModuleListener`, `visitPrebuiltModule`, `canonicalizeDefines`, `sanitizeDiagOpts`, `createScanCompilerInvocation`, `computePrebuiltModulesASTMap`, `AsyncModuleCompiles`, `AsyncModuleCompile`, `DependencyScanningAction::runInvocation`. Important scan flags include `ModulesStrictContextHash`, `ModulesSerializeOnlyPreprocessor`, `ModulesSkip*`, `ModulesShareFileManager`, `AllowPCHWithDifferentModulesCachePath`, and `ScanningOptimizations::{Macros,VFS}`.
- Dependencies: Uses Clang frontend pieces (`CompilerInstance`, `CompilerInvocation`, `ASTReader`, `GenerateModuleFromModuleMapAction`, `ReadPCHAndPreprocessAction`), dependency-scanning abstractions (`DependencyScanningService`, `DependencyActionController`, `ModuleDepCollector`), and LLVM threading/VFS/crash-recovery utilities.
- Integration role: This is the top-level execution path used by the worker. It prepares a scan-only `CompilerInvocation`, computes stable-directory/prebuilt-module state, attaches a `ModuleDepCollector`, runs preprocessing/PCH loading, and emits discovered module/file dependencies plus rewritten build commands.
- Risks: `checkHeaderSearchPaths` always returns `false`, so mismatch reporting is warning-only here; async module compilation clones compiler instances and relies on module-cache locking plus `CrashRecoveryContext`; `ModulesShareFileManager=true` explicitly trades thread-safety for performance; macro canonicalization intentionally bails out on non-simple macro spellings to avoid semantic changes.
- Study notes: Follow `DependencyScanningAction::runInvocation` first, then `ModuleDepCollector`, then `DependencyScanningWorkerFilesystem`. The stable-dir logic and prebuilt-module visitation are important if scanning correctness differs between cached/prebuilt and implicit modules.
