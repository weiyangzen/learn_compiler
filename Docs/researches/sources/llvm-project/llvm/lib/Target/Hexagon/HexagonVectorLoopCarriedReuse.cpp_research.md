# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp`
Implements a Hexagon loop pass that reuses previously computed HVX vector expressions across loop iterations by recognizing PHI-based loop-carried dependence chains (`DepChain`) and replacing a redundant use with a new PHI fed from preheader clones and a backedge value. Key symbols are `HexagonVLCRIterationLim`, `HexagonVectorLoopCarriedReuse{LegacyPass,Pass}`, `findLoopCarriedDeps`, `findValueToReuse`, `reuseValue`, `isEquivalentOperation`, and the large intrinsic-commutativity whitelist; it depends on LoopSimplify/LCSSA, IRBuilder, and Hexagon intrinsics, and is restricted to innermost single-block loops with a preheader. Risks/study notes: ownership is manual (`DepChain*` in `SetVector` plus explicit delete), the transform is deliberately narrow, `canReplace` excludes `hi/lo` intrinsics only, and the header’s operand-position rule is relaxed in code for commutative ops.
