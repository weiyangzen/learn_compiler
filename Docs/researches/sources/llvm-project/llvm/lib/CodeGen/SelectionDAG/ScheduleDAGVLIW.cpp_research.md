# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGVLIW.cpp

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGVLIW.cpp`
- Purpose: implements a top-down SelectionDAG scheduler for VLIW targets, using a priority queue plus a hazard recognizer.
- Important symbols: `ScheduleDAGVLIW`, `PendingQueue`, `HazardRec`, `releaseSucc`, `releaseSuccessors`, `scheduleNodeTopDown`, `listScheduleTopDown`, stats `NumNoops` and `NumStalls`, and scheduler registration `"vliw-td"`.
- Dependencies: `ScheduleDAGSDNodes`, `ResourcePriorityQueue`, `ScheduleHazardRecognizer`, `TargetInstrInfo`, and `TargetSubtargetInfo`.
- Integration role: orchestrates the top-down schedule while delegating ranking to `ResourcePriorityQueue` and hazard decisions to the target hazard recognizer. It emits explicit noops when hazards require them.
- Risks: asserts that assigned physreg deps are unsupported in this scheduler, so it is only valid for targets/workloads where the DAG plus hazard model are sufficient. Pending nodes become available strictly by depth/cycle, which assumes latency info is trustworthy.
- Study notes: contrast this with the bottom-up schedulers. This file is much smaller because most VLIW-specific sophistication lives in `ResourcePriorityQueue` and target hazard/resource models.
