# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GCMetadata.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GCMetadata.h`
- Purpose: declares GC metadata model and related analyses/passes for GC-root and safepoint-aware code generation.
- Important symbols: `GCPoint` and `GCRoot` are per-safepoint/root records; `GCFunctionInfo` owns per-function roots, safepoints, frame size, and explicit invalidation; `GCStrategyMap`, `CollectorMetadataAnalysis`, `GCFunctionAnalysis`, `GCLoweringPass`, and legacy `GCModuleInfo` provide both new-PM and legacy access patterns.
- Dependencies/integration: tied to IR `GCStrategy`, `Function`, `Module`, debug locs, `MCSymbol`; `GCLoweringPass` rewrites GC intrinsics and depends on module-level strategy discovery.
- Risks/study notes: header notes no liveness analysis is currently performed here, so all roots are assumed live; dual new-PM/legacy APIs coexist; `GCFunctionInfo` intentionally outlives `MachineFunction`, so it must stay free of machine-structure references.
