# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNRewritePartialRegUses.cpp

Source group: `group-006450-f7fad8adcaf4`
Grouped report: `Docs/researches/groups/group-006450-f7fad8adcaf4_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNRewritePartialRegUses.cpp`
- Purpose: rewrites partially used large virtual super-registers into smaller right-shifted register classes after `RenameIndependentSubregs`, reducing dependence on lane-mask tracking and improving later pressure/scheduling behavior.
- Important symbols: `GCNRewritePartialRegUsesImpl::rewriteReg` is the main transform; it collects used subregs, finds a smaller compatible register class, rewrites operands, and optionally updates `LiveIntervals`. `getMinSizeReg` and `getRegClassWithShiftedSubregs` search for the minimal allocatable/aligned class that can represent the used subregister pattern after right-shifting. `updateLiveIntervals` rewrites or rebuilds subranges for the new register. Caches (`SubRegs`, `SuperRegMasks`, `AllocatableAndAlignedRegClassMasks`) avoid repeated target queries. Both legacy and new pass-manager entry points are present.
- Dependencies: relies on `SIRegisterInfo` for subregister geometry, alignment, lane masks, and equivalent classes; optionally updates `LiveIntervals`; uses target register-class iteration utilities and machine-pass infrastructure.
- Integration role: this runs after independent-subreg renaming and before consumers that would otherwise pay the cost of tracking large partial super-registers. The comments explicitly tie it to simplifying later register-pressure calculation and helping code that is not lane-mask-aware.
- Risks: the transform assumes subregister geometry is discoverable via target metadata and that a smaller allocatable/aligned class exists. `updateLiveIntervals` has a fallback that throws away and recomputes the new interval when subranges do not line up exactly with used subregs; that is safe-looking but a hotspot for subtle LIS consistency issues. Debug operands using whole-register views are intentionally not fully fixed yet.
- Study notes: follow the search pipeline `rewriteReg -> getMinSizeReg -> getRegClassWithShiftedSubregs -> shiftSubReg/getSubReg`. The live-interval rewrite path is worth special attention because it handles the nontrivial cases the transform creates.
