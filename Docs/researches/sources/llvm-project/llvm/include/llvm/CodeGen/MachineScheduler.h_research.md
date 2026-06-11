# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineScheduler.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineScheduler.h`
- Purpose: primary MachineScheduler customization surface for MIR scheduling, covering pre-RA and post-RA DAG scheduling, heuristics, queueing, hazard/resource modeling, and pass entry points.
- Important symbols: `MachineSchedContext` bundles analyses/state; `MachineSchedRegistry` exposes CLI-selectable schedulers; `MachineSchedPolicy` and `MachineSchedStrategy` define per-region policy and pick/release callbacks; `ScheduleDAGMI` is the common scheduler driver; `ScheduleDAGMILive` adds liveness/register-pressure tracking; `SchedBoundary`, `ReadyQueue`, `SchedRemainder`, `ResourceSegments` support heuristic/resource accounting; `GenericScheduler` and `PostGenericScheduler` are default strategies; `createSchedLive` / `createSchedPostRA` are standard constructors; `MachineSchedulerPass` and `PostMachineSchedulerPass` are new-PM passes.
- Dependencies: heavily tied to `ScheduleDAG*`, `RegisterPressure`, `TargetSchedModel`, hazard recognizers, `LiveIntervals`, `MachineLoopInfo`, `MachineDominatorTree`, `AAResults`, and `MachineBlockFrequencyInfo`.
- Integration role: central backend scheduling API; targets plug in custom strategies, DAG mutations, or whole DAG schedulers without replacing the entire pass pipeline.
- Risks: very stateful interface with many phase-order assumptions (`initPolicy -> shouldTrackPressure -> initialize -> registerRoots`); pre/post-RA behavior differs; resource interval math and boundary bookkeeping are subtle; public globals like `PreRADirection`/`VerifyScheduling` make behavior flag-sensitive.
- Study notes: understand `MachineSchedStrategy` first, then `ScheduleDAGMI::schedule`, then `SchedBoundary`/resource logic, then `GenericScheduler` candidate selection; the large comment block at top is effectively the extension guide.
