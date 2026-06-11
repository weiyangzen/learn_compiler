# Research: sources/llvm-project/llvm/lib/CGData/StableFunctionMap.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CGData/StableFunctionMap.cpp`
Implements the main stable-function hash map used for global merging decisions: name interning, insertion, map merging, optional lazy-entry deserialization, query APIs, and `finalize` trimming/profitability filtering. Key configuration is a cluster of hidden `global-merging-*` flags controlling minimum merges/instructions/params and cost model weights; dependencies include `StableFunctionMapRecord` for lazy load and LLVM debug/ADT utilities. Risks/study notes: `finalize` mutates and may drop whole hash buckets on consistency or profitability checks, merging forces name re-interning across maps, and many APIs silently defeat lazy loading by deserializing everything.
