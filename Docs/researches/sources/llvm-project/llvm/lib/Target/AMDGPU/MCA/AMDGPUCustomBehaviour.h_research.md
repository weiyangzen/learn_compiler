# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/AMDGPUCustomBehaviour.h

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/AMDGPUCustomBehaviour.h`
- Purpose: declares llvm-mca extensions for AMDGPU-specific dispatch hazards and waitcnt operand restoration.
- Important symbols/config:
  - `AMDGPUInstrPostProcess` with `processWaitCnt()` / `postProcessInstruction()`.
  - `WaitCntInfo` bitset struct for `VmCnt`, `ExpCnt`, `LgkmCnt`, `VsCnt`.
  - `AMDGPUCustomBehaviour` members: `InstrWaitCntInfo`, `generateWaitCntInfo`, `handleWaitCnt`, `computeWaitCnt`, and helper classifiers (`isVMEM`, `isGWS`, `isAlwaysGDS`, `hasModifiersSet`).
- Dependencies: `AMDGPUBaseInfo.h`, `SmallVector`, `llvm/MCA/CustomBehaviour.h`.
- Integration role: the header defines the MCA-side contract and internal precomputed state needed by the `.cpp`.
- Risks: comments acknowledge intentional conservatism; consumers should treat modeled wait behavior as approximate rather than ISA-perfect.
- Study notes: read the comments here first; they explain why MCA needs custom logic beyond the schedule model.
