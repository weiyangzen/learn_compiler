# Research: sources/llvm-project/llvm/lib/CodeGen/MachineScheduler.cpp

Source group: `group-006294-0f19e584c540`
Grouped report: `Docs/researches/groups/group-006294-0f19e584c540_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineScheduler.cpp`

Implements LLVM’s machine-instruction scheduler pass machinery for both pre-register-allocation and post-register-allocation scheduling. The file owns pass registration, region discovery within `MachineBasicBlock`s, DAG scheduling drivers, generic scheduling heuristics, and DAG mutations for memory clustering and copy-constraining. Its stated contract is important: pre-RA scheduling preserves `LiveIntervals`, so it can run before register allocation.

Important entry points and configuration:
- `MachineSchedulerImpl` and `PostMachineSchedulerImpl` are the core runners; they populate `MachineSchedContext`, create a target-selected `ScheduleDAGInstrs`, and call `scheduleRegions(...)`.
- Legacy and new-pass-manager wrappers exist in parallel: `MachineSchedulerLegacy` / `PostMachineSchedulerLegacy` and `MachineSchedulerPass` / `PostMachineSchedulerPass`.
- CLI knobs materially affect behavior: direction (`misched-prera-direction`, `misched-postra-direction`), enable flags (`enable-misched`, `enable-post-misched`), pressure tracking (`misched-regpressure`), cyclic critical-path analysis (`misched-cyclicpath`), memop clustering (`misched-cluster`), ready-list cap (`misched-limit`), fast clustering controls, debug DAG dumping/viewing, and schedule-trace/resource-booking dumps.
- Statistics counters are extensive and encode which heuristic picked nodes in pre-RA vs post-RA mode, plus clustering/source-order outcomes. These are a primary observability surface for tuning.

Scheduling structure and integration role:
- `getSchedRegions(...)` partitions each block into regions bounded by calls, target scheduling boundaries, and fake uses; calls are explicitly unschedulable across because regmask clobbers are not modeled well enough here.
- `MachineSchedulerBase::scheduleRegions(...)` drives per-block/per-region scheduling, calling `startBlock`, `enterRegion`, `schedule`, `exitRegion`, `finishBlock`, and optionally `fixupKills`.
- `ScheduleDAGMI` is the base region scheduler: it builds the DAG, finds roots, initializes top/bottom ready queues, repeatedly calls `SchedImpl->pickNode(...)`, moves instructions, updates readiness, and reinserts debug values.
- `ScheduleDAGMILive` extends that with `LiveIntervals` and register-pressure tracking via `RegPressureTracker`; it computes per-node pressure deltas, tracks live-through/live-out effects, updates top/bottom pressure trackers as instructions move, and can compute cyclic critical path for single-block loops.
- The file is central glue between generic LLVM codegen analyses (`MachineLoopInfo`, `MachineDominatorTree`, `AAResults`, `LiveIntervals`, `MachineBlockFrequencyInfo`) and target hooks (`TargetMachine::createMachineScheduler`, `createPostMachineScheduler`, `TargetInstrInfo`, `TargetSchedModel`, `TargetLowering`, subtarget scheduling-policy overrides).

Heuristics and scheduling policy:
- `GenericScheduler` is the main pre-RA strategy. It can schedule top-down, bottom-up, or bidirectionally and weighs: physreg bias, register-pressure excess/critical/current max, stall avoidance, cluster cohesion, weak-edge pressure, critical-resource reduction, demanded-resource preference, latency reduction, then original node order.
- `PostGenericScheduler` is the post-RA counterpart with simpler heuristics: stall cycles, cluster cohesion, resource reduction/demand, latency, then node order.
- `SchedBoundary` models one frontier of scheduled code with ready/pending queues, cycle tracking, micro-op issue width, hazard recognizers, reserved-resource state, expected/dependent latency, and resource-limited vs latency-limited status.
- `SchedRemainder` accumulates unscheduled issue/resource counts for policy decisions.
- Helper functions such as `computeRemLatency`, `tryPressure`, `tryLatency`, and `biasPhysReg` are the comparison primitives behind the heuristic ladder.

DAG mutations and extensibility:
- `ScheduleDAGMutation` is anchored here; mutations are applied in `ScheduleDAGMI::postProcessDAG()`.
- `BaseMemOpClusterMutation` plus `LoadClusterMutation` / `StoreClusterMutation` post-process the DAG to add cluster edges for nearby loads/stores using target hooks like `getMemOperandsWithOffsetWidth(...)` and `shouldClusterMemOps(...)`. Fast clustering can trade fusion opportunities for compile-time control.
- `CopyConstrain` adds weak edges around local copies to encourage copy elimination/coalescing-friendly schedules using `LiveIntervals`.
- Scheduler selection is extensible through `MachineSchedRegistry`; visible built-ins include the generic converging scheduler, ILP max/min experimental schedulers, and a debug-only instruction shuffler.

Dependencies visible in this file:
- Heavy dependence on LLVM CodeGen DAG infrastructure: `ScheduleDAGInstrs`, `SUnit`, `SDep`, `ScheduleDFS`, hazard recognizers, register pressure, slot indexes, live intervals.
- Target integration is deep: sched models, processor resources, hazard recognizers, memory-op classification, subtarget policy overrides, scheduling-boundary queries, frame-lowering stack direction for FI comparison in clustering.
- Debug/diagnostic subsystems are first-class: `LLVM_DEBUG`, `GraphWriter`, `STATISTIC`, and optional graph viewing / textual trace dumping.

Risks and sharp edges visible in the implementation:
- Correctness around region boundaries is delicate: the file explicitly warns that schedulers inserting/removing instructions must keep cached region iterators valid.
- Cross-call scheduling is intentionally blocked because call regmask clobbers are not modeled sufficiently in the DAG.
- Register-pressure handling is complex and split across top/bottom trackers plus lane-mask-aware and non-lane-mask paths; mistakes here would silently perturb pre-RA quality or liveness preservation.
- Memop clustering can add artificial/cluster edges and optionally use a fast heuristic that knowingly loses some fusion opportunities.
- Resource modeling has two modes (`ReservedCycles` vs interval-based `ReservedResourceSegments`), and behavior depends on target schedule-model fidelity and buffering assumptions.
- Several debug-only assertions catch over-release and scheduling inconsistencies; release builds rely on the invariants holding.

Study notes:
- Read this file in layers: pass plumbing -> `scheduleRegions(...)` -> `ScheduleDAGMI::schedule()` / `ScheduleDAGMILive::schedule()` -> `GenericScheduler::pickNode(...)`.
- The most important conceptual split is between DAG construction/movement (`ScheduleDAGMI*`) and node-picking policy (`MachineSchedStrategy` implementations).
- For performance tuning, focus on `SchedBoundary`, `CandPolicy`, and the heuristic ordering in `GenericScheduler::tryCandidate(...)`.
- For target customization, the main hooks visible here are scheduler factory selection, subtarget policy overrides, hazard recognizers, sched model data, and memop clustering hooks.
- For debugging, the useful switches in this file are DAG print/view, schedule trace dumping, critical-path dumping, and `verify-misched`.
