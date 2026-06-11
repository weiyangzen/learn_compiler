# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHazardLatency.h

Source group: `group-006432-52a15ba000cb`
Grouped report: `Docs/researches/groups/group-006432-52a15ba000cb_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHazardLatency.h`
- Purpose: public declaration for the hazard-latency DAG mutation factory.
- Surface area is intentionally minimal: only `createAMDGPUHazardLatencyDAGMutation(MachineFunction *)`.
- Integration note: this header is the scheduler hook point; all policy lives in the `.cpp`.
