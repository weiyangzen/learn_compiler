# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDFS.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDFS.h`

- Purpose: declares a DFS-based metric framework for scheduling, mainly to compute subtree structure and instruction-level parallelism summaries over `SUnit` DAGs.
- Important symbols: `ILPValue` stores `(InstrCount, Length)` and compares values by cross-multiplying ratios; `SchedDFSResult` stores per-node `NodeData`, per-tree `TreeData`, subtree `Connection`s, and mutable connection levels used during scheduling.
- Key configuration: constructor parameters `IsBottomUp` and `SubtreeLimit` control traversal direction and the threshold for “significant” subtrees.
- Dependencies: relies on `ScheduleDAG.h` `SUnit` definitions, `SmallVector`, and `ArrayRef`.
- Integration role: `compute(ArrayRef<SUnit>)` populates metrics that a scheduler can query via `getNumInstrs`, `getILP`, `getSubtreeID`, `getSubtreeLevel`, and `scheduleTree`.
- Risks: comments explicitly note that the bottom-up ILP metric assumes a forest rooted at the bottom of the schedule; consumers must understand that this is a heuristic summary, not a general DAG-optimal metric.
- Study notes: distinguish node-local instruction counts from subtree-local counts; `SubtreeConnectLevels` is meant to change as scheduling progresses, so this result object is both an analysis cache and lightweight scheduling state.
