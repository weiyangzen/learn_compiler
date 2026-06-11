# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/ExplodedGraph.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/ExplodedGraph.h`
Purpose: defines the analyzer’s exploded graph node and graph containers, including predecessor/successor storage, deduplication, trimming, and optional reclamation. Important symbols are `ExplodedNode`, compact `NodeGroup`, `ExplodedGraph::{getNode, createUncachedNode, trim, reclaimRecentlyAllocatedNodes}`, `ExplodedNodeSet`, and LLVM `GraphTraits` specialization that skips trivial nodes when traversing. Integration role is the canonical state-space graph for `CoreEngine`/`ExprEngine`; risks are memory growth/path explosion, subtle sink/trivial-node behavior, and mutable graph topology after node creation.
