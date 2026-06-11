# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDAGMutation.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDAGMutation.h`

- Purpose: defines a minimal post-build mutation interface for `ScheduleDAGInstrs`.
- Important symbols: `ScheduleDAGMutation` with pure virtual `apply(ScheduleDAGInstrs *DAG)` and out-of-line `anchor()` for vtable emission.
- Dependencies: only depends on the forward-declared `ScheduleDAGInstrs` plus ABI/export support.
- Integration role: target or scheduler code can run graph rewrites after normal DAG construction without subclassing the entire DAG builder.
- Risks: the interface is intentionally unconstrained; mutations can easily introduce cycles or illegal dependencies if they do not respect `ScheduleDAGInstrs` invariants.
- Study notes: this header is policy-free; real behavior lives entirely in concrete mutation implementations elsewhere.
