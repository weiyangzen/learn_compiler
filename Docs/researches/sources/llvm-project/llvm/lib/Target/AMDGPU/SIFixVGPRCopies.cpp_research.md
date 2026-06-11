# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFixVGPRCopies.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFixVGPRCopies.cpp`
Purpose: very small post-RA style cleanup that adds implicit `EXEC` uses to VGPR copy instructions on SI/GCN. Important symbols: `SIFixVGPRCopies`, legacy and new-PM wrappers, and the loop adding `MachineOperand::CreateReg(AMDGPU::EXEC, false, true)` when `TII->isVGPRCopy(MI)` and the copy does not already read `EXEC`. Integration/risk: preserved-all pass intended to make lane-sensitive semantics explicit for backend consumers; correctness depends on `isVGPRCopy` being the right classifier.
