# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MacroFusion.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MacroFusion.h`
- Purpose: API for scheduling DAG mutation that forces fusible instruction pairs adjacent.
- Important symbols: `MacroFusionPredTy`, `hasLessThanNumFused`, `fuseInstructionPair`, `createMacroFusionDAGMutation`.
- Dependencies: `ScheduleDAGInstrs`, `ScheduleDAGMutation`, `SUnit`, target instruction/subtarget info.
- Integration role: target-provided fusion predicates feed a generic DAG mutation used by schedulers.
- Risks: fusion is represented with artificial edges, so incorrect predicates can overconstrain scheduling; API only supports pairs, not longer fused groups.
- Study notes: this is a scheduler mutation hook, not a standalone pass; read alongside `MachineScheduler` DAG mutation support.
