# Research: sources/llvm-project/llvm/lib/CodeGen/BranchRelaxation.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BranchRelaxation.cpp`
- Purpose: relaxes out-of-range machine branches by rewriting conditional branches, inserting trampolines, splitting blocks, or materializing indirect/unconditional long branches.
- Important symbols/configuration: internal `BranchRelaxation` class maintains per-block `BasicBlockInfo { Offset, Size }`, `TrampolineInsertionPoint`, `RelaxedUnconditionals`, `RegScavenger`, and methods `scanFunction`, `isBlockInRange`, `fixupConditionalBranch`, `fixupUnconditionalBranch`, `relaxBranchInstructions`.
- Dependencies/integration: depends on target sizing/range hooks (`getInstSizeInBytes`, `isBranchOffsetInRange`, `insertBranch`, `insertIndirectBranch`), section placement (`MBBSectionID`), live-ins/liveness repair, and block renumbering. It runs until no more branches need relaxation.
- Risks/study notes: block offsets are maintained approximately during edits and globally recomputed after any change; cross-section hot/cold handling is special-cased with trampolines; restore blocks for indirect branches can perturb CFG and section boundaries, so this pass is easy to break with target-specific branch semantics.
