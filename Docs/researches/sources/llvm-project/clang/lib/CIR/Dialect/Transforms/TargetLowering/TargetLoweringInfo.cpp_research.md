# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/TargetLoweringInfo.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/TargetLoweringInfo.cpp`
- Purpose: defines the default `TargetLoweringInfo` behavior.
- Important symbols/configuration: destructor plus `convertSyncScope`, which collapses all scopes to `cir::SyncScopeKind::System` by default.
- Dependencies/integration: used by `TargetLoweringPass` when rewriting atomic/load/store sync-scope attrs; overridden by target-specific subclasses as needed.
- Risks/study notes: default behavior is intentionally coarse and may lose finer-grained target sync scopes until specialized subclasses implement them.
