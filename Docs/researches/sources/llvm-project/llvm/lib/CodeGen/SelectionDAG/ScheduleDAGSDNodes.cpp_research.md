# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.cpp

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.cpp`
- Purpose: shared infrastructure for SDNode-based schedulers: builds the `SUnit` graph, computes dependencies/latencies, clusters loads, manages clones, and emits scheduled machine instructions plus debug info.
- Important symbols/configuration: `HighLatencyCycles` option; `newSUnit`, `Clone`, `BuildSchedGraph`, `BuildSchedUnits`, `AddSchedEdges`, `ClusterNeighboringLoads`, `computeLatency`, `computeOperandLatency`, `EmitSchedule`, `RegDefIter`.
- Dependencies: `SelectionDAG`, `InstrEmitter`, `TargetInstrInfo`, `TargetLowering`, `TargetRegisterInfo`, itineraries, debug-value support from `SDNodeDbgValue.h`, and machine-function metadata helpers.
- Integration role: all schedulers in this subset inherit from this class. It normalizes SelectionDAG into schedulable units, including glue grouping and passive-node filtering, then later lowers the scheduled sequence into `MachineInstr`s.
- Risks: graph construction overloads `SDNode::NodeId` as an `SUnit` index, so cloning and late mutation must keep that invariant consistent. Load clustering mutates nodes by adding/removing glue and depends on target hooks like `areLoadsFromSameBasePtr` and `shouldScheduleLoadsNear`.
- Study notes: the two most important phases are `BuildSchedUnits` and `AddSchedEdges`. `EmitSchedule` is also worth studying because it explains how schedule-time clones, physreg copies, debug values, call-site info, and metadata survive into MIR.
