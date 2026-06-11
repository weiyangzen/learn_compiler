# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMarkLastScratchLoad.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMarkLastScratchLoad.cpp`
- Purpose: machine pass for GFX12+ that marks spill/reload scratch loads which are provably the last use of a scratch slot, enabling cache-eviction-oriented memory flags.
- Key symbols/deps/integration: `AMDGPUMarkLastScratchLoad::run` walks `LiveStacks` intervals and `SlotIndexes`, backtracks within a live segment to find the last stack-slot load, and sets `MOLastUse` on its first `MachineMemOperand`; depends on `LiveIntervals`, `LiveStacks`, `SlotIndexes`, and `SIInstrInfo::isLoadFromStackSlot`.
- Risks/study notes: logic is limited to stack-slot loads, ignores segments live through block end, assumes first memoperand is the relevant scratch MMO, and returns `PreservedAnalyses::all()` even though it mutates MMO flags.
