# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerSGPRSpills.h

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerSGPRSpills.h`
Purpose: declaration of the new-pass-manager wrapper for SGPR spill lowering.

Important symbols/configuration:
- `SILowerSGPRSpillsPass`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- `getClearedProperties()` clears `IsSSA` and `NoVRegs`, because the pass introduces new virtual VGPRs.

Dependencies:
- Only `MachinePassManager.h`.

Integration role:
- Declares the pass’s key pipeline contract: it can break SSA/no-vreg invariants.

Risks:
- Any pipeline using this pass must tolerate new virtual registers after it runs.

Study notes:
- The header mirrors an important fact from the `.cpp`: SGPR-spill lowering is not a pure cleanup pass; it changes machine-function properties.
