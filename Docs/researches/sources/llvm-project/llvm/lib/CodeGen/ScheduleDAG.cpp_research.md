# Research: sources/llvm-project/llvm/lib/CodeGen/ScheduleDAG.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ScheduleDAG.cpp`
- Purpose: core implementation for scheduling DAG infrastructure: `ScheduleDAG`, `SUnit`, dependency manipulation, topological-order maintenance, and reverse-DFS subtree/ILP support.
- Important symbols: `SUnit::addPred/removePred`, depth/height invalidation and recomputation, `ScheduleDAGTopologicalSort`’s online order maintenance (`InitDAGTopologicalSorting`, `AddPred`, `DFS`, `Shift`, `IsReachable`), and `SchedDFSResult::compute/scheduleTree`.
- Dependencies: machine scheduling relies on `MachineFunction`, `TargetInstrInfo`, `TargetRegisterInfo`, hazard recognizers, and generic graph/debug support.
- Integration role: this is the reusable substrate under concrete schedulers; it tracks dependency counts, critical-path metrics, cycle detection, and optional debug dumps/graph views.
- Risks: many counters and cached metrics are manually maintained and easy to desynchronize; topological reachability caches only negative results because clients may remove preds without notifying the sorter.
- Study notes: separate the concerns: `SUnit` is local node bookkeeping, `ScheduleDAGTopologicalSort` is incremental cycle/order maintenance, and `SchedDFSResult` computes scheduling heuristics over data-edge subtrees.
