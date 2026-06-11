# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNMinRegStrategy.cpp

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNMinRegStrategy.cpp`
- Implements an experimental top-down scheduler aimed at minimizing live-register pressure, exported as `makeMinRegSchedule`.
- State is intentionally small: a ready queue `RQ`, a copied `NumPreds` array for “not yet scheduled” tracking, and per-candidate integer priority.
- Candidate selection is multi-stage: highest explicit priority first, then minimize the number of successors left not-ready, then maximize the number of successors made ready, then fall back to original program order (`NodeNum`).
- `bumpPredsPriority` is the distinctive heuristic: when a scheduled node leaves no ready successors, it propagates priority backward to predecessors of currently blocked successors, pushing the schedule toward completing dependency cones and reducing live ranges.
- `releaseSuccessors` decrements copied predecessor counts and enqueues newly ready nodes. The DAG itself is not mutated as aggressively as in the ILP scheduler.
- Integration role: used by `GCNIterativeScheduler` both as a direct scheduling strategy and as a fallback/best-schedule cache when occupancy needs to be recovered.
- Risks/study notes: readiness computations repeatedly rescan predecessor lists, so the heuristic is simple but potentially expensive on dense DAGs. It does not model latency, hazards, or target-specific special cases directly.
