# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Interval.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Interval.h`
- Purpose: generic ordered-interval abstraction used for instructions and memory DG nodes.
- Important symbols: `IntervalIterator`, `Interval<T>`, set-like operations `intersection`, `operator-`, `getUnionInterval`, and instruction-specific `notifyMoveInstr`.
- Dependencies/config: requires `T` to implement `getPrevNode`, `getNextNode`, and `comesBefore`; explicitly instantiated for `sandboxir::Instruction`.
- Integration role: shared utility for dependency graph coverage, memory-node spans, and region-like scheduling ranges.
- Risks: debug-time assertions enforce interval invariants; `notifyMoveInstr` is only SFINAE-enabled for `Instruction`, so misuse on other `T` is prevented but behavior is asymmetric across types.
- Study notes: intervals are contiguous in program order, not arbitrary sets; callers needing sparse subsets must manage that separately.
