# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerSGPRSpills.cpp

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerSGPRSpills.cpp`
Purpose: replaces/augments generic prolog/epilog handling for AMDGPU SGPR spills, preferring spill-to-VGPR-lane strategies and handling CSR SGPR spills.

Important symbols/configuration:
- Hidden option `amdgpu-num-vgprs-for-wwm-alloc` limits reserved VGPRs for whole-wave allocation.
- `SILowerSGPRSpills` stores `TRI`, `TII`, optional `LIS`/`SlotIndexes`, dominator tree, and `MachineCycleInfo`.
- Save/restore discovery: `calculateSaveRestoreBlocks`.
- CSR insertion helpers: `insertCSRSaves`, `insertCSRRestores`, `updateLiveness`.
- SGPR spill lowering logic in `run` calls `SIMachineFunctionInfo::allocateSGPRSpillToVGPRLane` and `SIRegisterInfo::eliminateSGPRToVGPRSpillFrameIndex`.
- `updateLaneVGPRDomInstr` tracks where to insert `IMPLICIT_DEF` for virtual lane VGPRs so defs dominate all uses.
- `determineRegsForWWMAllocation` reserves physical VGPRs for whole-wave spill/copy support.
- `getCycleDomBB` adjusts insertion points when a dominating spill sits inside a cycle.

Dependencies:
- Strongly coupled to `SIMachineFunctionInfo`, `SIRegisterInfo`, `SIFrameLowering`, `SISpillUtils`, machine cycle analysis, dominator info, live intervals, slot indexes.
- Uses frame-info save/restore points and stack object metadata.

Integration role:
- Runs after spill pseudo creation but before final frame-offset finalization.
- Can eliminate SGPR spill stack objects by remapping them into VGPR lanes.
- Updates reserved-register policy for later WWM-aware VGPR allocation.

Risks:
- File comments explicitly state the pass must never create new SGPR virtual registers.
- Correctness depends on dominance of inserted `IMPLICIT_DEF`s for lane VGPRs, especially in unstructured CFG / cycles.
- Mixing CSR spills, virtual VGPR-lane spills, and later PEI/stack-slot-coloring requires consistent bookkeeping; stale frame-index mappings would be dangerous.
- The new-PM wrapper returns `PreservedAnalyses::all()` unconditionally even though the pass mutates MIR; that is visible here and worth verifying against pipeline expectations.

Study notes:
- The main decision split is CSR SGPR spill to physical VGPR lane versus ordinary SGPR spill to virtual VGPR lane.
- `run` contains most integration logic; helper functions mostly manage save/restore placement and dominance-safe setup.
- The pass also adjusts the reserved SGPR used for EXEC copies depending on whether virtual VGPR-lane spills were created.
