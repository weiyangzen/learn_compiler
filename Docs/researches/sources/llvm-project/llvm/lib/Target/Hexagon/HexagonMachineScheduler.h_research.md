# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineScheduler.h

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineScheduler.h`
- Purpose: declares the Hexagon-specific VLIW resource model and scheduler subclasses.
- Important symbols: `HexagonVLIWResourceModel`, `HexagonConvergingVLIWScheduler`, overridden `hasDependence`, `createVLIWResourceModel`, `SchedulingCost`.
- Dependencies: `MachineScheduler.h`, `RegisterPressure.h`, `TargetSubtargetInfo.h`, `VLIWMachineScheduler.h`.
- Integration role: API surface for plugging Hexagon scheduling policy into LLVM’s machine scheduler.
- Risks: header contains no state of its own; contract correctness depends on base scheduler invariants.
- Study notes: read alongside the `.cpp`; the interface is intentionally minimal.
