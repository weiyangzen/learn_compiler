# Research: sources/llvm-project/llvm/lib/CodeGen/ScheduleDAGInstrs.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ScheduleDAGInstrs.cpp`
- Purpose: builds a scheduling DAG over a machine basic block region by creating `SUnit`s for real instructions and adding register, memory, barrier, and debug-placement dependencies.
- Important symbols: `buildSchedGraph`, `initSUnits`, `addSchedBarrierDeps`, `addPhysRegDeps`/`addVRegDefDeps`/`addVRegUseDeps`, `Value2SUsMap` plus `reduceHugeMemNodeMaps`, `fixupKills`, and `addEdge/canAddEdge`.
- Dependencies/configuration: uses `LiveIntervals`, `RegPressureTracker`, `AAResults`, `MachineFrameInfo`, `PseudoSourceValue`, lane masks, `TargetSchedModel`, and hidden tuning flags such as `enable-aa-sched-mi`, `use-tbaa-in-sched-mi`, `dag-maps-huge-region`, and `dag-maps-reduction-size`.
- Integration role: this is the MI-level DAG construction engine for the machine scheduler; it also feeds pressure diffs, tracks debug values adjacent to scheduled instructions, and maintains a topological-sort helper for later edge additions.
- Risks: the file mixes many invariants: reverse region walk ordering, lane-mask-sensitive virtual-register bookkeeping, coarse fallback barriers when alias maps grow huge, and target-dependent physreg latency modeling. Bugs here can silently under- or over-constrain scheduling.
- Study notes: the memory-dependence design is key: identified objects map to per-value load/store chains, while unanalyzable or oversized cases collapse into barrier chains to cap compile-time cost.
