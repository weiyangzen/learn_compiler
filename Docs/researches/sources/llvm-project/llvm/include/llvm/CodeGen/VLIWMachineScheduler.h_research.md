# Research: sources/llvm-project/llvm/include/llvm/CodeGen/VLIWMachineScheduler.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/VLIWMachineScheduler.h`
Purpose: declares LLVM’s VLIW-oriented machine scheduler components: a packet/resource model, a scheduler DAG subclass, and a converging bidirectional scheduling strategy. Important symbols/configuration: `VLIWResourceModel` tracks `DFAPacketizer`, packet contents, and packet counts; `VLIWMachineScheduler` overrides `schedule`; `ConvergingVLIWScheduler` owns top/bottom `VLIWSchedBoundary` queues, hazard/resource tracking, pressure heuristics, candidate ranking enums, and scheduling-cost hooks. Dependencies include `MachineScheduler`, `TargetSchedule`, DFA packetization, pressure tracking, hazard recognizers, and `TargetSubtargetInfo`. Integration role: specialized scheduler for packetized/VLIW targets where bundle legality and resource packing matter directly during scheduling. Risks/study notes: heuristics are intentionally complex and stateful; packet/resource logic sits on top of generic scheduling, so mis-modeled hazards or pressure costs can easily trade correctness or code quality for packet density.
