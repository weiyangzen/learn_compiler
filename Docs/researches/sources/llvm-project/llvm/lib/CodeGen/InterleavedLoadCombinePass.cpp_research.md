# Research: sources/llvm-project/llvm/lib/CodeGen/InterleavedLoadCombinePass.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InterleavedLoadCombinePass.cpp`
- Purpose: pre-pass that discovers leftover IR shuffle/load patterns representing interleaved loads and rewrites them into a wide-load-plus-shuffles form that `InterleavedAccessPass` can recognize.
- Important symbols: `InterleavedLoadCombineImpl` orchestrates discovery and replacement; `VectorInfo` models each vector’s loaded element offsets, source loads/instructions, base pointer, and final shuffle; `Polynomial` proves relative address relationships through arithmetic/GEP chains.
- Key logic: `VectorInfo::compute*` recursively abstracts shuffles, bitcasts, and loads into per-element polynomials; `findPattern()` groups compatible `VectorInfo` lines by factor/base pointer/block; `combine()` checks deadness, MemorySSA dominance, dominator constraints, and target cost before inserting a wide aligned load and replacement shuffles.
- Dependencies: requires `MemorySSA`, `MemorySSAUpdater`, `DominatorTree`, `TargetTransformInfo`, `TargetLowering`, `TargetPassConfig`, `DataLayout`, and optimization remarks.
- Integration role: intended to run immediately before `InterleavedAccessPass`; it leaves old instructions dead rather than erasing them directly, relying on later cleanup.
- Risks: address proof machinery is intentionally conservative and can become undefined if arithmetic stops matching supported forms; transform is rejected if any intermediate instruction has outside uses or if target interleaved cost is not strictly better.
- Study notes: the `Polynomial` comments are unusually detailed and explain the soundness assumptions behind offset reasoning. This file is more about proving legality/cost than directly emitting target-specific operations.
