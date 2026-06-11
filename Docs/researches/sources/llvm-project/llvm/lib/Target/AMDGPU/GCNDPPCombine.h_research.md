# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNDPPCombine.h

Source group: `group-006448-b283d6213cd6`
Grouped report: `Docs/researches/groups/group-006448-b283d6213cd6_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNDPPCombine.h`

- Purpose: declaration for the new-pass-manager form of the DPP combine pass.
- Important symbols/config:
  - `GCNDPPCombinePass` derives from `OptionalPassInfoMixin`.
  - `run(MachineFunction&, MachineFunctionAnalysisManager&)` is the pass entry point.
  - `getRequiredProperties()` requires `MachineFunctionProperties().setIsSSA()`.
- Dependencies/integration:
  - Includes only `MachinePassManager.h`; implementation lives in `GCNDPPCombine.cpp`.
  - This is the public hook used by the AMDGPU pass pipeline when running the new PM.
- Risks:
  - Minimal on its own; the main integration constraint is the SSA requirement, which must remain consistent with the implementation’s assumptions.
- Study notes:
  - This header is intentionally thin; all meaningful combine logic is in the `.cpp`.
