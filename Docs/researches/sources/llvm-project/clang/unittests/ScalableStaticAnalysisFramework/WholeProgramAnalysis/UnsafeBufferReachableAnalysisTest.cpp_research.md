# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/WholeProgramAnalysis/UnsafeBufferReachableAnalysisTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/WholeProgramAnalysis/UnsafeBufferReachableAnalysisTest.cpp`
- Purpose: black-box tests graph reachability for `UnsafeBufferReachableAnalysis` from `PointerFlow` plus unsafe-buffer starter summaries.
- Important symbols: helpers to build `LUSummary`, insert `PointerFlowEntitySummary` and `UnsafeBufferUsageEntitySummary`, `computeReachables`, and `singlePartition` topology driver.
- Dependencies/integration: composes three analyses/results through `AnalysisDriver`: `PointerFlowAnalysisResult`, `UnsafeBufferUsageAnalysisResult`, and `UnsafeBufferReachableAnalysisResult`.
- Risks/study notes: all tests use a single “partition” distribution of edges/starters, with an explicit FIXME noting future partitioned/subgraph algorithms. Coverage is topology-oriented rather than AST-oriented, which makes it a good semantic spec for forward reachability.
