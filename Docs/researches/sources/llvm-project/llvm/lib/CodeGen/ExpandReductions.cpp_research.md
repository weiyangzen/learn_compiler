# Research: sources/llvm-project/llvm/lib/CodeGen/ExpandReductions.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ExpandReductions.cpp`
- Purpose: lowers vector reduction intrinsics to shuffle trees or explicit loops, letting targets defer reduction legalization until just before codegen.
- Important symbols/config: `expandReductions()` collects eligible `IntrinsicInst`s; uses `getArithmeticReductionInstruction`, `getMinMaxReductionRecurKind`, `getShuffleReduction`, `expandReductionViaLoop`, and ordered-reduction helpers.
- Dependencies: target choice comes from `TargetTransformInfo::shouldExpandReduction` and preferred shuffle style; optional `DominatorTree`/`LoopInfo` are used for scalable-vector loop expansion.
- Integration role: function pass under both PMs; preserves DT/LI analyses after rewriting.
- Risks: fixed-vector shuffle lowering is skipped for non-power-of-two lane counts; floating max/min shuffle expansion requires `nnan`; ordered floating add/mul only handled when FMF disallow reassociation.
- Study notes: reduction handling splits into three regimes: fixed-vector shuffle, scalable-vector loop, and special i1 logical-and/or canonicalization via bitcast-and-compare.
