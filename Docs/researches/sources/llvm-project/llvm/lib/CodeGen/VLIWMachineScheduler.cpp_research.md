# Research: sources/llvm-project/llvm/lib/CodeGen/VLIWMachineScheduler.cpp

Source group: `group-006316-a413a64d32b6`
Grouped report: `Docs/researches/groups/group-006316-a413a64d32b6_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/VLIWMachineScheduler.cpp`
- Purpose: implements a VLIW-oriented machine scheduler that combines classic DAG scheduling with packet/resource modeling, hazard checking, and register-pressure-aware candidate selection.
- Key symbols/config: `VLIWResourceModel`, `VLIWMachineScheduler::schedule`, `ConvergingVLIWScheduler`; hidden knobs include `ignore-bb-reg-pressure`, `use-newer-candidate`, `misched-verbose-level`, `check-early-avail`, `vliw-misched-reg-pressure`.
- Important mechanics: `VLIWResourceModel` uses a target `DFAPacketizer` plus dependency checks to decide packet fit and cycle breaks; scheduler builds DAG/reg-pressure state, maintains top/bottom ready boundaries, scores candidates with latency/resource/blocking/reg-pressure/zero-latency heuristics, and can schedule top-down, bottom-up, or bidirectionally.
- Dependencies/integration: relies on `ScheduleDAGMI`, `MachineScheduler` infrastructure, `TargetSchedModel`, hazard recognizers, register pressure trackers, `MachineLoopInfo`, and target-specific packetizer / hazard hooks.
- Risks/study notes: heuristics are intentionally approximate and heavily target-sensitive; resource availability is not a full legality proof, just a scheduling heuristic; packet membership influences later candidate costs, so scheduling order can shift quickly with small target-model changes; study `SchedulingCost`, `pickNodeFromQueue`, and `VLIWResourceModel::reserveResources`.
