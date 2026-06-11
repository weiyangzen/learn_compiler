# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SwitchLoweringUtils.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SwitchLoweringUtils.h`
- Purpose: shared data structures and algorithms for lowering `switch` into ranges, jump tables, bit tests, and compare/branch trees.
- Important symbols: `SwitchCG::CaseCluster`/`CaseClusterKind`, `CaseBlock`, `JumpTable`, `JumpTableHeader`, `BitTestBlock`, `SwitchWorkListItem`, and orchestrator base `SwitchLowering`.
- Dependencies: SelectionDAG types (`SDLoc`, `ISD::CondCode`, `MVT`), IR switch/cmp types, target lowering/machine data, branch probabilities, and profiling (`PSI`, `BFI`).
- Integration role: `SelectionDAGBuilder` and other lowering paths populate `SwitchCases`, `JTCases`, and `BitTestCases` using these helpers, then later emit target-specific CFG/code for the chosen form.
- Risks: `CaseBlock` uses a union of `ISD::CondCode` and GISel `PredInfoPair`, so producer/consumer must respect which lowering path is active. Probability-guided splitting and jump-table clustering depend on accurate profile data.
- Study note: comments document the interface boundary between switch analysis and actual code emission; `findJumpTables`, `findBitTestClusters`, and `computeSplitWorkItemInfo` are the main policy points.
