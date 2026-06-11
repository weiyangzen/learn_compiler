# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHazardLatency.cpp

Source group: `group-006432-52a15ba000cb`
Grouped report: `Docs/researches/groups/group-006432-52a15ba000cb_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUHazardLatency.cpp`
- Purpose: a small `ScheduleDAGMutation` that inflates certain data-edge latencies so the scheduler leaves more room for hardware wait hazards not modeled well by baseline scheduling data.
- Trigger conditions are narrow: it only runs when the subtarget reports `hasVALUMaskWriteHazard()` and the wave mode is Wave64.
- Main rule: for each VALU instruction, boost latency by `MaskLatencyBoost = 3` on non-control successor deps where the successor is also VALU and the dependency register is an SGPR.
- Special exclusions: `V_READLANE_B32` and `V_READFIRSTLANE_B32` are skipped even though they are VALU-class opcodes.
- Dependencies: `GCNSubtarget`, `SIInstrInfo::isVALU`, `SIRegisterInfo::isSGPRReg`, `MachineRegisterInfo`, and generic scheduler DAG APIs.
- Integration role: `createAMDGPUHazardLatencyDAGMutation()` is the factory the AMDGPU scheduler can plug in around instruction scheduling.
- Risks/study notes: this is intentionally heuristic, not a full hazard recognizer; a fixed multiplier may over/under-constrain some kernels, and the logic only reasons over explicit DAG deps and SGPR-typed registers.
