# Research: sources/llvm-project/llvm/lib/CodeGen/PostRASchedulerList.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PostRASchedulerList.cpp`
- Purpose: implements post-register-allocation top-down list scheduling over `MachineInstr` DAG regions, with latency priority, hazard checking, optional anti-dependence breaking, and explicit noop/stall handling.
- Important symbols/config: `EnablePostRAScheduler`, `EnableAntiDepBreaking`, `DebugDiv/DebugMod`; `PostRAScheduler` drives block/region traversal; `SchedulePostRATDList` owns `AvailableQueue`, `PendingQueue`, `HazardRec`, `AntiDepBreak`, `Sequence`, and DAG `Mutations`. `Sequence` uses `nullptr` as a scheduled noop sentinel.
- Dependencies/integration: built on `ScheduleDAGInstrs`, `LatencyPriorityQueue`, `ScheduleHazardRecognizer`, `AntiDepBreaker`, `AliasAnalysis`, `MachineLoopInfo`, and target hooks such as `enablePostRAScheduler`, `getAntiDepBreakMode`, `getCriticalPathRCs`, `getPostRAMutations`, `insertNoop`. Runs only on `NoVRegs` machine functions and preserves CFG/domtree/loop analyses.
- Risks/study notes: scheduling walks blocks bottom-up by regions but schedules each region top-down, so hazard state is conservatively reset at region start; anti-dep breaking can rebuild the DAG after register rewrites; legality and performance depend heavily on target hazard recognizer behavior and `PreEmitNoops`; debug values are explicitly spliced out/in during emission.
