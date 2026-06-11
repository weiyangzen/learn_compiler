# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM55.td

Source group: `group-006484-853d3cd1fda5`
Grouped report: `Docs/researches/groups/group-006484-853d3cd1fda5_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM55.td`
- Purpose: defines a Cortex-M55 model covering both scalar Thumb scheduling and MVE/VFP execution, with approximate dual-issue support for Thumb1-reducible instructions.
- Important symbols/configuration: `CortexM55Model` with `IssueWidth = 2`, `MicroOpBufferSize = 0`, `MispredictPenalty = 3`, `LoadLatency = 4`, `PostRAScheduler = 1`, `FullInstRWOverlapCheck = 1`; resources `M55UnitALU`, `M55UnitVecALU`, `M55UnitVecFPALU`, `M55UnitLoadStore`, `M55UnitVecSys`, `M55UnitVecIntFP`.
- Dependencies: uses generic ARM write/read classes, `InstRW`, `SchedAlias`, `SchedReadAdvance`, and many opcode regexes for MVE-specific pseudos/opcodes (`MVE_*`).
- Integration role: models two separate concerns in one file: scalar issue behavior for Thumb code and beat-based MVE execution. MVE ops use `ReleaseAtCycles=[2]` to represent two 64-bit beats of a 128-bit vector instruction, while scalar dual issue is approximated via `SingleIssue = 0/1` and special “DI” write classes.
- Risks: comments explicitly say dual-issue classification is optimistic because scheduling happens before Thumb2 size reduction; some VMOV resource-group modeling is called out as potentially unclear; `CompleteModel = 0` indicates partial coverage. This file is highly regex-driven and sensitive to opcode naming.
- Study notes: the most important conceptual split is `DX`/`CX` scalar timing versus MVE `E2/E3/...` write classes. For MVE, latency and overlap are encoded mostly through pipeline choice plus `ReleaseAtCycles`, not large itinerary tables.
