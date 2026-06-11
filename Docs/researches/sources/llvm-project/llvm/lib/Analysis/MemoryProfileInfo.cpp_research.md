# Research: sources/llvm-project/llvm/lib/Analysis/MemoryProfileInfo.cpp

Source group: `group-006257-c04a7c5498c2`
Grouped report: `Docs/researches/groups/group-006257-c04a7c5498c2_research.md`

## `sources/llvm-project/llvm/lib/Analysis/MemoryProfileInfo.cpp`
- Purpose: Provides utilities for memprof metadata interpretation, call-stack trie construction, context pruning, and attaching allocation attributes/metadata to calls.
- Important symbols/configuration: CLI options `MemProfReportHintedSizes`, `MemProfKeepAllNotColdContexts`, `MinClonedColdBytePercent`, `MinCallsiteColdBytePercent`, `MinPercentMaxColdSize`, `MemProfKeepContextSizeInfo`, `MemProfUseAmbiguousAttributes`; helpers `metadataIncludesAllContextSizeInfo`, `buildCallstackMetadata`, `getMIBStackNode`, `getMIBAllocType`; core type `CallStackTrie`.
- Dependencies: Uses LLVM metadata APIs (`MDNode`, `MDString`, `ValueAsMetadata`), constants/types, and `OptimizationRemarkEmitter`.
- Integration role: Aggregates profile contexts into a trie, trims/prunes contexts based on cold/not-cold heuristics, converts hot to not-cold when cloning support is limited, and finally either adds a `memprof` function attribute or attaches `MD_memprof` plus optional “ambiguous” attributes and remarks.
- Risks: Metadata merging is intentionally simplistic (`getMergedMemProfMetadata`/`getMergedCallsiteMetadata` keep the first node). Heuristic pruning thresholds materially affect cloning pressure and what context detail survives. Behavior differs when rebuilding from existing metadata versus fresh profile input.
- Study notes: `buildAndAttachMIBMetadata()` is the best top-level entry. Then read `buildMIBNodes()` and `saveFilteredNewMIBNodes()` to understand how context trees are collapsed into the minimal metadata set LLVM wants to carry forward.
