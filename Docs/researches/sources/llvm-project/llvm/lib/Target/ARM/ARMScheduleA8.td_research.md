# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA8.td

Source group: `group-006484-853d3cd1fda5`
Grouped report: `Docs/researches/groups/group-006484-853d3cd1fda5_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA8.td`
- Purpose: defines Cortex-A8 scheduling for LLVM ARM using a large legacy `ProcessorItineraries` table plus a minimal `SchedMachineModel` wrapper.
- Important symbols/configuration: `A8_Pipe0`, `A8_Pipe1`, `A8_LSPipe`, `A8_NPipe`, `A8_NLSPipe`; `CortexA8Itineraries`; `CortexA8Model` with `IssueWidth = 2`, `LoadLatency = 2`, `MispredictPenalty = 13`, `CompleteModel = 0`.
- Dependencies: heavily keyed by external itinerary class IDs such as `IIC_iALUi`, `IIC_fpALU32`, `IIC_VLD1`; uses TableGen scheduling primitives like `FuncUnit`, `InstrStage`, `InstrItinData`, `SchedMachineModel`.
- Integration role: drives pre-MachineScheduler style timing/resource decisions for A8, especially integer dual-issue, dedicated load/store, and NEON/VFP execution timing. The machine model mostly delegates to the itinerary table via `let Itineraries = CortexA8Itineraries`.
- Risks: hand-maintained timings with many approximations and `FIXME`s; several multi-register ops use `-1` “dynamic uops”; `LoadLatency` is explicitly optimistic and may disagree with itinerary operand cycles; `CompleteModel = 0` signals partial coverage for the newer scheduler path.
- Study notes: the file is organized by execution domain: integer ALU/mul, loads/stores, branch, VFP, then NEON. A8 modeling is still predominantly itinerary-centric rather than resource-write/read-centric.
