# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFixSGPRCopies.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFixSGPRCopies.h`
Purpose: declares the new-PM wrapper for the SGPR-copy fixer. Important symbols: `SIFixSGPRCopiesPass` with `run(MachineFunction&, MachineFunctionAnalysisManager&)`. Integration/risk: behavior is entirely in the `.cpp`; header just exposes machine-pass-manager integration.
