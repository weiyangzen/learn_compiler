# Research: sources/llvm-project/llvm/include/llvm/Analysis/MemoryProfileInfo.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryProfileInfo.h`
- Purpose: utilities for memprof metadata and for building a trie of call-stack contexts to derive allocation-type hints.
- Important symbols: `metadataIncludesAllContextSizeInfo`, `buildCallstackMetadata`, `getMIBStackNode`, `getMIBAllocType`, `removeAnyExistingAmbiguousAttribute`, `addAmbiguousAttribute`, `CallStackTrie`, `buildAndAttachMIBMetadata`, `addSingleAllocTypeAttribute`, templated `CallStack`.
- Dependencies: uses `MDNode`, `ModuleSummaryIndex` memprof types such as `AllocationType` and `ContextTotalSize`, plus `OptimizationRemarkEmitter`.
- Integration role: bridges profiled allocation contexts to IR metadata/attributes for later optimization and ThinLTO summary handling.
- Risks/study notes: `CallStackTrie` folds multiple contexts into bitmask-typed trie nodes, so ambiguity handling is a core concern; the header shows distinct behavior when rebuilding from existing metadata versus fresh profile match, which is likely where heuristics live.
