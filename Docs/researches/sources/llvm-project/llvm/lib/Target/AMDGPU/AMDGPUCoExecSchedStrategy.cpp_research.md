# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCoExecSchedStrategy.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCoExecSchedStrategy.cpp`
Purpose: Implements a pre-RA machine scheduling strategy aimed at maximizing AMDGPU coexecution and balancing critical hardware-unit pressure.  
Key symbols/config: `GCNNoopPostScheduleDAG`, `classifyFlavor`, `HardwareUnitInfo::{insert,markScheduled,getNextTargetSU}`, `CandidateHeuristics` resource-pressure collection/sorting, `AMDGPUCoExecSchedStrategy::{pickNode,pickNodeFromQueue,tryCandidateCoexec,tryEffectiveStall}`, plus scheduler factory functions.  
Dependencies/integration: builds on `GCNSchedStrategy`, `ScheduleDAGMI`, `TargetSchedModel`, `SIInstrInfo`, `SIRegisterInfo`, and machine-scheduler ready queues; selected via `createGCNCoExecMachineScheduler`, with a no-op post-RA scheduler also provided.  
Risks/study notes: strategy is explicitly top-down only and assumes valid instruction scheduling models; `InstructionFlavor::MultiCycleVALU` is prioritized in initialization but `classifyFlavor` currently only returns `SingleCycleVALU`, so multi-cycle specialization appears dependent on future/other classification logic; many heuristics depend on DAG reachability and release-cycle estimates, so subtle changes can perturb schedule stability.
