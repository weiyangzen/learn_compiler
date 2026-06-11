# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA55.td

Source group: `group-006410-49506a3e3082`
Grouped report: `Docs/researches/groups/group-006410-49506a3e3082_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA55.td`
Defines the Cortex-A55 scheduler model and is also described as the default compromise for `-mcpu=generic`, so it is intentionally not a pure hardware-faithful model. It is in-order and mostly dual-issue (`MicroOpBufferSize = 0`, `IssueWidth = 2`, `LoadLatency = 4`, `MispredictPenalty = 8`, `PostRAScheduler = 1`, `CompleteModel = 0`) and explicitly marks `HasSVE` and `HasMTE` unsupported.

Key symbols include split load/store resources (`CortexA55UnitLd`, `St`), dual FP ALU/MAC resources, NEON helper classes for D/Q forms (`CortexA55WriteVd`, `CortexA55WriteVq`) and many named aliases such as `CortexA55WriteDotVq_4`, `CortexA55WriteMlaVq_4`, `CortexA55WriteAluVq_3`. Vector load/store coverage is more detailed than A53, including explicit multi-cycle structure load/store helpers and LDP helpers (`CortexA55WriteLDP1/2/4`). Dependencies are LLVM scheduling primitives and AArch64 instruction definitions; integration role is to act as the generic in-order Arm baseline for scalar, FP, and large ASIMD subsets. Risks: the file is explicitly a compromise model, not an exact A55 description; `CompleteModel = 0` and `FullInstRWOverlapCheck = 0` also indicate partial/inexact coverage. Study notes: the NEON D/Q helper hierarchy is the fastest way to understand this file, since many later `InstRW` rules simply classify instructions into those reusable latency/resource buckets.
