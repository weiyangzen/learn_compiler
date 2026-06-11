# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleContextTracker.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleContextTracker.h`
- Purpose: trie-based context-sensitive sample-profile tracker for CSSPGO, supporting lookup, merging, and profile updates after inlining.
- Important symbols: `ContextTrieNode`, `SampleContextTracker`, `ContextSamplesTy`, BFS `Iterator`, maps `FuncToCtxtProfiles` and `ProfileToNodeMap`.
- Dependencies/integration: depends on `FunctionSamples`, `SampleContext`, `CallBase`, `DILocation`, and supports both context lookup and generation of merged context-less profiles.
- Risks/study notes: context identity is path-based from trie root; profile mutability after inlining (`markContextSamplesInlined`, promote/merge methods) is a major behavioral point. The iterator is breadth-first, which matters if consumers assume traversal order.
