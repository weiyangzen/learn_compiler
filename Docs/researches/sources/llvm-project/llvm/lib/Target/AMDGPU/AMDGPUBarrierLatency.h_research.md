# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUBarrierLatency.h

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUBarrierLatency.h`
- Purpose: minimal declaration for the barrier-latency DAG mutation factory.
- Important symbols/config: `createAMDGPUBarrierLatencyDAGMutation(MachineFunction *MF)`.
- Dependencies: `ScheduleDAGMutation` and `MachineFunction`.
- Integration role: header used by scheduler configuration code to request the AMDGPU-specific mutation without exposing implementation details.
- Risks: none beyond standard factory/API coupling.
- Study notes: all real behavior is in the `.cpp`; this file is purely the interface boundary.
