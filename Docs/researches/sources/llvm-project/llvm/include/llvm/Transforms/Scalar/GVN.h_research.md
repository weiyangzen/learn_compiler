# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/GVN.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/GVN.h`
Purpose: major public interface for classic GVN, GVN hoist, and GVN sink. Key symbols: `GVNOptions`, `GVNPass`, nested `ValueTable` and `LeaderMap`, many PRE/load-elimination helpers, legacy factory `createGVNPass`, `GVNHoistPass`, `GVNSinkPass`. Dependencies: AA, domtree, MemDep, MemorySSA, loop info, optimization remarks, complex IR/value-numbering state. Integration: core scalar optimization pass with configurable PRE and memory-analysis strategy; also exports legacy/new-PM construction points. Risks/study notes: this header exposes large algorithmic surface and mutable state; option combinations around MemDep/MemorySSA/PRE are central to compile-time vs. optimization tradeoffs.
