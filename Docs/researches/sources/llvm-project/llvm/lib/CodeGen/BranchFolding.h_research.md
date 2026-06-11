# Research: sources/llvm-project/llvm/lib/CodeGen/BranchFolding.h

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BranchFolding.h`
- Purpose: declares the `BranchFolder` utility used by both pass managers.
- Important symbols/configuration: state includes `MergePotentials`, `SameTails`, `EHScopeMembership`, `EnableTailMerge`, `EnableHoistCommonCode`, `MinCommonTailLength`, and cached analyses/interfaces (`MBFIWrapper`, `MBPI`, `PSI`, `TII`, `TRI`, `MRI`, `MLI`).
- Dependencies/integration: exposes only `OptimizeFunction`; all detailed transforms are private helpers (`replaceTailWithBranchTo`, `SplitMBBAt`, `ComputeSameTails`, `OptimizeBlock`, `HoistCommonCodeInSuccs`, etc.), matching the implementation file closely.
- Risks/study notes: this header makes the class stateful across one optimization run, so understanding member invariants is important; `MergePotentialsElt` and `SameTailElt` are central to the tail-merging algorithm.
