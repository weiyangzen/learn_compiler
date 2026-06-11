# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNIterativeScheduler.h

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNIterativeScheduler.h`
- Declares `GCNIterativeScheduler`, a `ScheduleDAGMILive` subclass with four strategy modes: `SCHEDULE_MINREGONLY`, `SCHEDULE_MINREGFORCED`, `SCHEDULE_LEGACYMAXOCCUPANCY`, and `SCHEDULE_ILP`.
- Important types are `TentativeSchedule` and `Region`. A `Region` tracks current MIR bounds and pressure plus an optional detached “best schedule” candidate.
- Key dependencies are `GCNRegPressure` and LLVM machine scheduler infrastructure; the class also stores a `GCNUpwardRPTracker` and saved DAG mutations.
- Important methods correspond to the orchestration responsibilities: region collection (`enterRegion`), end-of-pass dispatch (`finalizeSchedule`), pressure measurement, region sorting, detached schedule capture, occupancy maximization, and schedule application.
- Integration role: the header exposes a scheduler driver that can test multiple backends against the same region and commit only occupancy-safe results.
- Risks/study notes: much of the complexity is in templated range-generic scheduling/pressure functions, so behavior depends on whether the schedule is attached `SUnit*` data or detached `MachineInstr*` order.
