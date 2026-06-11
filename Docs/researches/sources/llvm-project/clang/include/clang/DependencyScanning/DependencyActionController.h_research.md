# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyActionController.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyActionController.h`
Purpose: callback interface for customizing dependency scanning behavior. Important symbols: `ModuleOutputKind` and virtual hooks like `lookupModuleOutput`, `initializeScanInvocation`, `initialize/finalize`, module-build hooks, `finalizeModuleInvocation`, and optional cache key generation. Dependencies: compiler instance/invocation types and `ModuleDeps`. Integration role: policy/control injection point used by the dependency scanner to adapt invocations, outputs, and caching without hardcoding driver behavior. Risks/study notes: `clone` and `lookupModuleOutput` are required and expected to be thread-safe; implementers must preserve scanner invariants while mutating invocations.
