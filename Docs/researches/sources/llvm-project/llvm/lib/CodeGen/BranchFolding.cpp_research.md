# Research: sources/llvm-project/llvm/lib/CodeGen/BranchFolding.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BranchFolding.cpp`
- Purpose: implements machine-level CFG cleanup after register allocation: tail merging, branch simplification/forwarding, dead block removal, common-code hoisting, and some tail-call folding.
- Important symbols/configuration: legacy and new-PM entrypoints (`BranchFolderLegacy`, `BranchFolderPass::run`); knobs `enable-tail-merge`, `tail-merge-threshold`, `tail-merge-size`; core methods `OptimizeFunction`, `TailMergeBlocks`, `OptimizeBranches`, `HoistCommonCode`. Statistics include `NumDeadBlocks`, `NumBranchOpts`, `NumTailMerge`, `NumHoist`, `NumTailCalls`.
- Dependencies/integration: uses `MachineFunction`, `MachineBranchProbabilityInfo`, `MachineBlockFrequencyInfo`, `ProfileSummaryInfo`, `MachineLoopInfo`, jump table info, liveness (`LivePhysRegs`), EH-scope tracking, and many `TargetInstrInfo` hooks (`analyzeBranch`, `reverseBranchCondition`, `ReplaceTailWithBranchTo`, etc.). It preserves/updates machine CFG shape for downstream codegen.
- Risks/study notes: correctness depends heavily on analyzable branches, EH scope compatibility, and live-in repair when merging/splitting blocks; many heuristics are layout-sensitive (`AfterBlockPlacement`) and size/profile-sensitive; the file mixes profitability logic with CFG surgery, so tracing one transform end-to-end is the best way to study it.
