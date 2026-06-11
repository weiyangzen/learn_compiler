# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachinePipeliner.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePipeliner.h`
- Purpose: declares LLVM’s machine software pipeliner, centered on Swing Modulo Scheduling and optional window scheduling.
- Important symbols: `MachinePipeliner` legacy pass caches loop/target state and dispatches scheduling; `SwingSchedulerDDGEdge`, `LoopCarriedEdges`, and `SwingSchedulerDDG` provide an explicit dependence-graph abstraction with loop-carried/validation-only edges; `SwingSchedulerDAG` extends `ScheduleDAGInstrs` to compute MII, recurrences, node order, dependence mutations, and final schedule emission; `NodeSet` ranks recurrence groups; `ResourceManager` models DFA/MRT resource reservation and resource-constrained MII; `SMSchedule` stores cycle-to-SUnit placement, validates/normalizes, and finalizes the pipelined kernel.
- Dependencies: extensive scheduler stack: DFA packetizer, dominators, ORE, machine scheduler, register class info, schedule DAGs, alias analysis, target itinerary/model data, window scheduler.
- Integration role: one of the most complex machine loop transforms, combining dependence analysis, resource modeling, register pressure heuristics, and final MIR rewriting.
- Risks: many algorithms assume tracked liveness, valid loop structure, and sched-model support; loop-carried dependence handling is partly layered on top of `SUnit` rather than native to it, which the comments call out as historically awkward; schedule validation and “extra” edges preserve behavior that may not be theoretically minimal.
- Study notes: start with `MachinePipeliner`, then `SwingSchedulerDDG`, then `SwingSchedulerDAG::schedule`; pay attention to how anti-deps on PHIs are converted into distance-1 data deps, and how `ResourceManager` switches between DFA and MRT models.
