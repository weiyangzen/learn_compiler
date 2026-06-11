# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA320.td

Source group: `group-006410-49506a3e3082`
Grouped report: `Docs/researches/groups/group-006410-49506a3e3082_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA320.td`
Defines the TableGen scheduling model for Cortex-A320 as an in-order, single-issue AArch64 core (`MicroOpBufferSize = 0`, `IssueWidth = 1`, `LoadLatency = 5`, `PostRAScheduler = 1`, `CompleteModel = 0`). It models separate integer/branch/load-store/PAC/SIMD-FP resources (`CortexA320UnitALU`, `MAC`, `Div`, `LdSt`, `B`, `PAC`, `VALU`, `VMAC`, `VMC`) with `BufferSize = 0`, then maps generic AArch64 `Write*` classes onto those resources.

Important symbols are the helper write classes (`CortexA320Write`, `CortexA320MCWrite`, `CortexA320MC_RC0Write`), BF16 mixed-resource writes (`CortexA320Write_11cyc_1VMAC_1VALU`, `...16cyc...`), PAC branch write (`CortexA320Write_PAC_B`), and many specialized vector load/store writes with explicit `ReleaseAtCycles`. The file depends on LLVM scheduling infrastructure (`SchedMachineModel`, `ProcResource`, `SchedWriteRes`, `InstRW`, `ReadAdvance`, predicates like `RegShiftedPred`) plus AArch64 instruction names/regex groups defined elsewhere. Its integration role is to feed MachineScheduler and cost heuristics for Cortex-A320, including broad PAC, ASIMD, crypto, BF16, and especially SVE coverage. Main risks are maintenance fragility from the huge regex-based `InstRW` surface, partial-model status (`CompleteModel = 0`), and disabled overlap validation (`FullInstRWOverlapCheck = 0`). Study notes: compare this file with A510; it is structurally very similar but with much stricter single-issue/in-order assumptions and different latencies.
