# Research: sources/llvm-project/llvm/include/llvm/CodeGen/CalcSpillWeights.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/CalcSpillWeights.h`
- Purpose: declares spill-weight normalization and `VirtRegAuxInfo`, which computes spill weights and allocation hints for virtual registers.
- Important symbols: free `normalizeSpillWeight`, class `VirtRegAuxInfo`, methods `calculateSpillWeightAndHint`, `calculateSpillWeightsAndHints`, `copyHint`, `isRematerializable`, `allUsesAvailableAt`, and protected `weightCalcHelper`/`normalize`.
- Dependencies: live interval/register-allocation infrastructure (`SlotIndexes`, `LiveIntervals`, `VirtRegMap`, `MachineLoopInfo`, `MachineBlockFrequencyInfo`, `ProfileSummaryInfo`).
- Integration role: shared register-allocation utility feeding heuristics for spilling and hinting.
- Risks: normalization formula intentionally dampens small-interval slot-gap artifacts with `25 * SlotIndex::InstrDist`; tuning errors here directly affect allocator quality. Header comment has a typo in “returnexd”, suggesting this area may not be frequently edited.
- Study notes: the design allows subclass overrides of `normalize`, so targets or allocators can adjust policy without replacing the broader helper.
