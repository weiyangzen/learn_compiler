# Research: sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/Scheduler.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/Scheduler.h`
Purpose: models out-of-order scheduler behavior from dispatch through issue and completion. Important symbols: `SchedulerStrategy`/`DefaultSchedulerStrategy`, queue sets (`WaitSet`, `PendingSet`, `ReadySet`, `IssuedSet`), `BusyResourceUnits`, `HadTokenStall`, and APIs for dispatch, issue, ready selection, dependency/resource-pressure analysis, and per-cycle promotion. Dependencies: `LSUnit`, `ResourceManager`, `Support.h`, `MCSchedModel`. Integration role: execute stage drives it every cycle; dispatch stage feeds instructions into it after ROB/PRF checks. Risks/study notes: ready-ordering is policy-driven and default ranking is age/users heuristic, so reported bottlenecks are scheduler-policy sensitive rather than architectural truth.
