# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDAG.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDAG.h`
This is the core scheduling DAG framework shared by SelectionDAG and MachineInstr schedulers. Important symbols are `SDep` (with dependency/order kinds and latency), `SUnit` (node state, preds/succs, height/depth, scheduling flags), `SchedulingPriorityQueue`, `ScheduleDAG`, graph traits/iterators, and `ScheduleDAGTopologicalSort`; dependencies include `MachineInstr`, `TargetLowering`, `TargetMachine`, `MachineRegisterInfo`, and scheduler descriptors. Integration role: common substrate for constructing, querying, visualizing, and incrementally updating scheduling dependencies and ready queues. Risks/study notes: boundary nodes are special and lack normal IDs, weak/artificial deps have distinct semantics from strong deps, height/depth caches can go stale unless dirtied correctly, and dynamic topological updates are complex enough that cycle/reachability bugs here would affect many schedulers.
