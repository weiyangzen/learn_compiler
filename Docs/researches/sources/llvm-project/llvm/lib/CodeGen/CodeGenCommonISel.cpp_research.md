# Research: sources/llvm-project/llvm/lib/CodeGen/CodeGenCommonISel.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CodeGenCommonISel.cpp`
- Purpose: hosts utility code shared by SelectionDAG and GlobalISel, mainly stack-protector block-splitting support, FP class-test inversion heuristics, and limited debug-info salvage.
- Important symbols/configuration: `StackProtectorDescriptor::addSuccessorMBB`, `findSplitPointForStackProtector`, `invertFPClassTestIfSimpler`, `salvageDebugInfoForDbgValue`; helper `MIIsInTerminatorSequence` recognizes copies/implicit defs/debug ops and selected `G_*` ops that belong to terminator-copy sequences.
- Dependencies/integration: uses `MachineBasicBlock`, `MachineFunction`, `TargetInstrInfo`, `TargetOpcode`, `BranchProbabilityInfo`, and `DIExpression`. The salvage path currently only understands `COPY` and `G_TRUNC`.
- Risks/study notes: stack-protector splitting is sensitive to ABI-mandated physical-register copy sequences and tail-call frame-setup/destroy patterns; debug salvage is intentionally narrow and capped by expression-size limits, so most transformations are not salvageable here.
