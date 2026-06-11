# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineScheduler.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineScheduler.cpp`
- Purpose: customizes LLVM’s VLIW machine scheduler resource model and candidate scoring for Hexagon.
- Important symbols: `HexagonVLIWResourceModel::hasDependence`, `HexagonConvergingVLIWScheduler::createVLIWResourceModel`, `SchedulingCost`.
- Core logic: suppresses dependence edges for `.cur` load formation and any pair `canExecuteInBundle`; boosts scheduling cost for `.cur`-eligible loads when resource-available from the active top/bottom queue.
- Dependencies: generic `MachineScheduler`, `VLIWMachineScheduler`, Hexagon `InstrInfo`/`Subtarget`.
- Integration role: target scheduler hook that encourages bundle formation and specific load pairing without rewriting MIR itself.
- Risks: relaxing dependence edges is only safe if `mayBeCurLoad`/`canExecuteInBundle` are exact; overly permissive answers could allow illegal bundle shapes or hazard violations.
- Study notes: behavior is tiny but high leverage; to understand actual effect, inspect where this scheduler is installed and how `PriorityTwo` compares to base heuristics.
