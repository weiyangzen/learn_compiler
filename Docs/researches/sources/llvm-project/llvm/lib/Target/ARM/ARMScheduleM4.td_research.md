# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM4.td

Source group: `group-006484-853d3cd1fda5`
Grouped report: `Docs/researches/groups/group-006484-853d3cd1fda5_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM4.td`
- Purpose: provides a simple Cortex-M4 scheduling model for LLVM ARM, treating the core as essentially single-pipeline, in-order.
- Important symbols/configuration: `CortexM4Model` with `IssueWidth = 1`, `MicroOpBufferSize = 0`, `LoadLatency = 2`, `MispredictPenalty = 2`, `PostRAScheduler = 1`, extensive `UnsupportedFeatures`; single resource `M4Unit`.
- Dependencies: relies on generic ARM `Write*`/`Read*` sched classes and TableGen helpers `WriteRes`, `InstRW`, `ReadAdvance`; matches many instructions by `instregex`.
- Integration role: gives broad-brush latency classification for M4 integer and FP instructions without detailed pipeline/resource partitioning. It also gates the model to M-class/non-NEON/non-ARM states via `UnsupportedFeatures`.
- Risks: intentionally coarse; many instructions are bucketed into latency-1 or latency-2 classes; regex-based coverage can hide omissions or accidental overmatching; `CompleteModel = 0` means this is not exhaustive. Vector `WriteVLD*`/`WriteVST*` are defined even though M4 lacks NEON, mainly for model completeness and shared backend expectations.
- Study notes: the file is best read as policy buckets, not microarchitecture detail: loads/MAC/div at 2 cycles, stores and most ALU at 1, FP MAC at 3, FP div/sqrt at 14.
