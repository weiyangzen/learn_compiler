# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Scheduler.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/Scheduler.h`
- Purpose: bottom-up list scheduler used both for legality checking and for reordering instructions to make vectorization possible.
- Important symbols: `PriorityCmp`, `ReadyListContainer`, `SchedBundle`, `Scheduler`, `SchedulerInternalsAttorney`, `trySchedule`, `trimSchedule`, `scheduleAndUpdateReadyList`.
- Dependencies/config: built on `DependencyGraph`, SandboxIR `Context` callbacks, and AA.
- Integration role: core mechanism behind “can these instructions be scheduled together?” queries in legality, and behind actual clustering/reordering when vectorizing.
- Risks: scheduler state is complex and mutable (`ReadyList`, DAG, bundle map, schedule top iterator, callbacks). Temporary scheduling, rescheduling, and bundle ownership all create opportunities for stale pointers or inconsistent counts if invariants break.
- Study notes: control/other dependencies are not fully represented in the DAG and are compensated for in the ready list; that split is an important design choice.
