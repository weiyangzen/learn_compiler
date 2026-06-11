# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCoExecSchedStrategy.h

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCoExecSchedStrategy.h`
Purpose: Declares the coexecution scheduling abstractions, instruction-flavor taxonomy, debug reasons, hardware-unit accounting, and the scheduler strategy class.  
Key symbols/config: `InstructionFlavor`, `getFlavorName/getFlavorShortName`, `FlavorGroups`, `AMDGPUSchedReason`, `HardwareUnitInfo`, `CandidateHeuristics`, and `AMDGPUCoExecSchedStrategy`.  
Dependencies/integration: interfaces against `GCNSchedStrategy`, `MachineScheduler`, `SUnit`, `SchedBoundary`, `ScheduleDAGMI`, and AMDGPU `SI*` target classes.  
Risks/study notes: comments document intended invariants well, especially the agreement between dependency scheduling and critical-resource scheduling; header shows `HardwareUnitInfo` state is mutable scheduling metadata, not architectural truth, so call ordering matters.
