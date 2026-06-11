# Research: sources/llvm-project/llvm/lib/CodeGen/CalcSpillWeights.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CalcSpillWeights.cpp`
- Purpose: computes spill weights and register-allocation hints for virtual registers, including rematerialization discounts and copy-based hint ordering.
- Important symbols/configuration: `VirtRegAuxInfo::calculateSpillWeightsAndHints`, `calculateSpillWeightAndHint`, `weightCalcHelper`; helpers `copyHint`, `isRematerializable`, `allUsesAvailableAt`, `isLiveAtStatepointVarArg`, `canMemFoldInlineAsm`.
- Dependencies/integration: relies on `LiveIntervals`, `VirtRegMap`, `MachineLoopInfo`, `MBFI`, `ProfileSummaryInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, and `MachineRegisterInfo` hint APIs. Spillability and weight directly feed register allocation heuristics.
- Risks/study notes: several non-obvious penalties/bonuses exist: loop-exiting live-outs get a 3x boost, rematerializable intervals get 0.5x, hinted intervals 1.01x; zero-length intervals may be marked unspillable unless live at reg masks/statepoint varargs/inline asm fold sites.
