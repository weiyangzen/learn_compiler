# Research: sources/llvm-project/llvm/lib/CodeGen/SwitchLoweringUtils.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SwitchLoweringUtils.cpp`
Purpose: shared switch-lowering utilities for SelectionDAG and GlobalISel, focused on case clustering, jump-table formation, and bit-test formation.

Important symbols/configuration:
- Utility functions: `getJumpTableRange()`, `getJumpTableNumCases()`, `sortAndRangeify()`.
- Major algorithms:
  - `findJumpTables()` does density checks, then dynamic programming to partition clusters into minimal dense regions.
  - `buildJumpTable()` emits jump-table metadata structures and a dispatch MBB.
  - `findBitTestClusters()` similarly partitions for bit-test lowering.
  - `buildBitTests()` aggregates masks per destination.
  - `computeSplitWorkItemInfo()` balances probability when building BST-style lowering.
- Uses `PartitionScores` to break ties in favor of better code shapes.

Dependencies:
- `TargetLowering` profitability hooks: `areJTsAllowed`, `isSuitableForJumpTable`, `isSuitableForBitTests`, `rangeFitsInWord`.
- `FunctionLoweringInfo`, `MachineJumpTableInfo`, `ProfileSummaryInfo`, `BlockFrequencyInfo`.

Integration role:
- Shared decision logic for lowering LLVM `switch` into jump tables, bit tests, or compare trees.
- Produces `JTCases` / `BitTestCases` records consumed by later target-specific lowering.

Risks:
- Heuristics are optimization-level-sensitive; several algorithms bail at `-O0`.
- Uses `std::memmove` on cluster storage during in-place compaction, so cluster object layout assumptions matter.
- Bit-test lowering is limited by pointer bit width and destination count.
- Comments note some known heuristic limitations, especially around dense consecutive ranges and bit-test partition optimality.

Study notes:
- Read `sortAndRangeify()` first; most later logic assumes sorted, merged range clusters.
- The DP in `findJumpTables()` is the core profitability algorithm and is explicitly linked to the cited paper.
