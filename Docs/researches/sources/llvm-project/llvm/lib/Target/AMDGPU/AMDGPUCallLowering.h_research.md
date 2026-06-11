# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallLowering.h

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallLowering.h`
- Purpose: public declaration of the AMDGPU GlobalISel call-lowering class.
- Important symbols/config:
  - Public API: `lowerReturn`, `lowerFormalArguments`, `lowerCall`, plus AMDGPU-specific helpers for tail calls and implicit-input passing.
  - Private helpers: parameter lowering, return lowering, `addOriginalExecToReturn`.
  - Static hooks declared for calling-convention assignment: `CCAssignFnForCall`, `CCAssignFnForReturn`.
- Dependencies: `CallLowering`, `GCNSubtarget`, `SIMachineFunctionInfo`, `MachineInstrBuilder`.
- Integration role: exposes the AMDGPU-specific call-lowering surface to GlobalISel and documents the major customization points present in the implementation.
- Risks: interface is broad and closely tied to AMDGPU ABI details; changes in calling convention or special-input rules ripple through many helpers.
- Study notes: use it as the high-level index before reading the `.cpp`; the method list closely mirrors the major lowering paths.
