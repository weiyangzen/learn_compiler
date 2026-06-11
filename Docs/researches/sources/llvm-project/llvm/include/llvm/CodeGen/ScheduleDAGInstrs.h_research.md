# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDAGInstrs.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleDAGInstrs.h`

- Purpose: declares `ScheduleDAGInstrs`, the core `MachineInstr`-level scheduling DAG builder/scheduler base used after instruction selection. It owns region state, builds `SUnit` nodes, records register/memory dependencies, and exposes hooks for concrete schedulers.
- Important symbols: `VReg2SUnit`, `VReg2SUnitOperIdx`, `PhysRegSUOper`, `RegUnit2SUnitsMap`, `VReg2SUnitMultiMap`, `UnderlyingObject`, and `ScheduleDAGInstrs` itself. Key flags are `RemoveKillFlags`, `ScheduleSingleMIRegions`, `CanHandleTerminators`, and `TrackLaneMasks`.
- Key state/configuration: per-region members `BB`, `RegionBegin/End`, `NumRegionInstrs`, `MISUnitMap`; dependency trackers `Defs`, `Uses`, `CurrentVRegDefs`, `CurrentVRegUses`; memory-dependence support via optional `BatchAAResults`, `BarrierChain`, `UnknownValue`; debug/repair support via `DbgValues`, `LiveRegs`, and `fixupKills`.
- Dependencies: builds on `ScheduleDAG`, `MachineBasicBlock`, `TargetSchedModel`, `LiveRegUnits`, alias analysis (`AAResults`/`BatchAAResults`), lane masks, and register-pressure helpers (`RegPressureTracker`, `PressureDiffs`, `LiveIntervals`).
- Integration role: concrete schedulers override `schedule()` and optionally block/region lifecycle hooks. `buildSchedGraph()` is the main entry for converting a scheduling region into `SUnit`s with physreg/vreg/memory/barrier edges; `addEdge`, `canAddEdge`, and `Topo` support later graph mutation and reachability checks.
- Risks: correctness hinges on subtle dependency construction, especially memory aliasing, barrier handling for huge regions, lane-mask tracking, and terminator scheduling when `CanHandleTerminators` is enabled. `newSUnit()` asserts the backing `SUnits` vector does not reallocate mid-build, so storage assumptions are explicit.
- Study notes: focus on the lifecycle `startBlock` -> `enterRegion` -> `buildSchedGraph` -> `schedule` -> `exitRegion` -> `fixupKills`; the protected helpers divide dependency construction by physreg/vreg def/use category and are the likely extension points for target-specific behavior.
