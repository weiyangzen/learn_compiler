# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNILPSched.cpp

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNILPSched.cpp`
- Implements a standalone bottom-up ILP-oriented scheduler over `ScheduleDAG` SUnits, exported as `makeGCNILPScheduler`.
- Core data structures are `PendingQueue`, `AvailQueue`, current cycle tracking, and a per-node Sethi-Ullman number cache (`SUNumbers`).
- `CalcNodeSethiUllmanNumber` computes a register-pressure-biased priority metric from predecessors; `getNodePriority` special-cases pure producers/consumers such as stores or nodes without register defs/uses.
- Candidate ranking combines several heuristics: critical path (`depth`/`height` and `Latency` via `BUCompareLatency`), Sethi-Ullman number, closeness to scheduled successors, and a “scratch” estimate based on predecessor count.
- The scheduler mutates `SUnit` scheduling state (`height`, `NumSuccsLeft`, `isScheduled`) while building the schedule, then restores the original DAG from a full saved copy at the end. That preservation step is central to safe integration.
- Integration role: this is one backend used by `GCNIterativeScheduler` for regions that want higher ILP while still checking occupancy/reg-pressure after the fact.
- Risks/study notes: the implementation explicitly assumes `SUnit` can be copied/restored by value. Heuristics are fixed constants (`MaxReorderWindow = 6`) and do not directly model target register pressure or hazards. Control dependencies are mostly ignored in priority calculations.
