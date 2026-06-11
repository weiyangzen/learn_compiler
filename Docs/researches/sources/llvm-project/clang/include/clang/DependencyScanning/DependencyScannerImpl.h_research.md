# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScannerImpl.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyScannerImpl.h`
Purpose: internal helper declarations for implementing dependency scanning actions/workers. Important symbols: `DependencyScanningAction` and helper factories/utilities like `createDiagOptions`, `DiagnosticsEngineWithDiagOpts`, `TextDiagnosticsPrinterWithOutput`, `createCompilerInvocation`, `canonicalizeDefines`, `createScanCompilerInvocation`, `createDependencyOutputOptions`, `initializeScanCompilerInstance`, `computePrebuiltModulesASTMap`, and `initializeScanInstanceDependencyCollector`. Dependencies: dependency-scanning filesystem/collector infrastructure, compiler instance/invocation, diagnostics, VFS. Integration role: ties together sanitized invocations, scan instances, dependency collectors, and worker filesystems for actual scanning execution. Risks/study notes: this header exposes many lifecycle steps; ordering matters because invocation canonicalization, prebuilt-module mapping, and collector initialization all depend on prior scan-instance setup.
