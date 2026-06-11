# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageAnalysis.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageAnalysis.h`
- Purpose: whole-program result types for initial unsafe-buffer collection and propagated reachability.
- Important symbols: `UnsafeBufferUsageAnalysisResult`, `UnsafeBufferReachableAnalysisResult`, two static analysis-name constants, maps keyed by `EntityId`.
- Dependencies/integration/risk: depends on pointer-flow-compatible `EntityPointerLevelSet` data; the split between seed set and reachable set suggests multi-phase analyses with propagation dependence elsewhere.
