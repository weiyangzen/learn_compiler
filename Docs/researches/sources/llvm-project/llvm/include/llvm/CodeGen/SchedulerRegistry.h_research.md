# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SchedulerRegistry.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SchedulerRegistry.h`

- Purpose: declares the registry used to register and discover SelectionDAG instruction schedulers.
- Important symbols: `RegisterScheduler`, static `Registry`, and the scheduler factory declarations such as `createBURRListDAGScheduler`, `createHybridListDAGScheduler`, `createFastDAGScheduler`, `createVLIWDAGScheduler`, and `createDefaultScheduler`.
- Dependencies: depends on `MachinePassRegistry`, `CodeGenOptLevel`, `ScheduleDAGSDNodes`, and `SelectionDAGISel`.
- Integration role: schedulers register themselves by constructing `RegisterScheduler` nodes; `SelectionDAGISel` or related code can enumerate `getList()` or install registry listeners.
- Risks: this is registry plumbing only; correctness depends on the factory signatures matching `ScheduleDAGSDNodes *(SelectionDAGISel *, CodeGenOptLevel)` and on lifecycle-managed add/remove in constructor/destructor.
- Study notes: the header separates scheduler discovery from scheduler implementation and is specific to SelectionDAG schedulers, not `MachineInstr` schedulers in general.
