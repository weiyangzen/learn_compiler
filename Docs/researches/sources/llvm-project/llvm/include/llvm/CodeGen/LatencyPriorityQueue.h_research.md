# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LatencyPriorityQueue.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LatencyPriorityQueue.h`
- Purpose: declares a latency-oriented `SchedulingPriorityQueue` implementation for instruction scheduling.
- Important symbols: comparator `latency_sort`, queue class `LatencyPriorityQueue`, tracked data `NumNodesSolelyBlocking`, and core methods `push`, `pop`, `remove`, `scheduledNode`, plus helpers `AdjustPriorityOfUnscheduledPreds` and `getSingleUnscheduledPred`.
- Dependencies: `ScheduleDAG`, `SUnit`, and config macros for dump support.
- Integration role: scheduler heuristic plug-in prioritizing high-latency or sole-blocking nodes to reduce critical path length in basic-block scheduling.
- Risks/invariants: queue state depends on `SUnits` lifetime and repeated recomputation of `NumNodesSolelyBlocking`; `addNode` just resizes bookkeeping, so real prioritization occurs in push/pop/scheduled callbacks. `isBottomUp` is hardcoded false.
- Study notes: the interesting logic will be in the comparator and `scheduledNode` bookkeeping; the header already shows the heuristic’s two axes: latency height and sole-predecessor pressure.
