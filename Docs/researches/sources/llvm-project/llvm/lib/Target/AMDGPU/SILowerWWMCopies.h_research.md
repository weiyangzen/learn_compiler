# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerWWMCopies.h

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerWWMCopies.h`
Purpose: declaration of the new-pass-manager wrapper for WWM copy lowering.

Important symbols/configuration:
- `SILowerWWMCopiesPass`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.

Dependencies:
- Only `MachinePassManager.h`.

Integration role:
- Exposes the pass to the machine pass pipeline.

Risks:
- No properties/preservation details in the header; behavior is entirely in the implementation.

Study notes:
- Minimal pass shell.
