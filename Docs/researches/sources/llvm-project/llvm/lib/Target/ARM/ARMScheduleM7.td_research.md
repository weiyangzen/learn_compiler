# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM7.td

Source group: `group-006484-853d3cd1fda5`
Grouped report: `Docs/researches/groups/group-006484-853d3cd1fda5_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM7.td`
- Purpose: defines a Cortex-M7 in-order dual-issue model with separate load, store, ALU, MAC, branch, VFP, and SIMD resources.
- Important symbols/configuration: `CortexM7Model` with `IssueWidth = 2`, `MicroOpBufferSize = 0`, `LoadLatency = 2`, `MispredictPenalty = 4`; resources such as `M7UnitLoad`, `M7UnitStore`, `M7UnitALU`, `M7UnitShift1/2`, `M7UnitMAC`, `M7UnitVFP`, `M7UnitVPort`, `M7UnitSIMD`.
- Dependencies: depends on generic ARM `Write*`/`Read*` types plus extensive `InstRW` regex overrides; uses custom read-advance classes (`M7Read_ISS`, `M7Read_EX2`, `M7Read_EX3`) to model operand stage requirements.
- Integration role: provides a resource-partitioned schedule for scalar, DSP-extension, load/store, and VFP ops, including restrictions like `SingleIssue` and `BeginGroup` for slot/issue behavior. It also defines missing FP opcode schedules locally where generic mappings are insufficient.
- Risks: several comments admit effective scheduling latency differs from true latency, especially for FP divide/sqrt and MAC chains; many non-general-purpose and memory forms are approximated with issue restrictions rather than full pipeline detail; regex coverage for Thumb encodings is large and easy to drift from opcode naming.
- Study notes: this model is stage-oriented. The file repeatedly maps instruction classes to EX1/EX2/EX3 timing by combining resource writes with read-advance adjustments, which is the key to understanding why some loads/stores, shifts, and VFP ops use extra helper writes instead of just different latency numbers.
