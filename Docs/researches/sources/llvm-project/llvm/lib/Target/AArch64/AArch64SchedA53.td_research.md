# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA53.td

Source group: `group-006410-49506a3e3082`
Grouped report: `Docs/researches/groups/group-006410-49506a3e3082_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA53.td`
Defines a simpler Cortex-A53 machine model with full completion (`CompleteModel = 1`) for an in-order dual-issue core (`IssueWidth = 2`, `MicroOpBufferSize = 0`, `LoadLatency = 3`, `MispredictPenalty = 9`). It explicitly excludes newer architectural features via `UnsupportedFeatures = !listconcat(SVEUnsupported.F, PAUnsupported.F, SMEUnsupported.F, [HasMTE, HasCSSC, HasMOPS, HasMOPS_GO])`, so the file focuses on classic AArch64/NEON/FP behavior.

Important configuration includes simple resources (`A53UnitALU`, `MAC`, `Div`, `LdSt`, `B`, `FPALU`, `FPMDS`), coarse latency assignments for generic `Write*` classes, and vector load/store helpers (`A53WriteVLD1`..`VLD5`, `A53WriteVST1`..`VST3`). The main distinctive logic is in `ReadAdvance`: shifted/extended register operands use `SchedReadVariant` aliases (`A53ReadISReg`, `A53ReadIEReg`) to model earlier operand need only when shift/extend is actually active. Integration-wise this supplies scheduling/cost data for a legacy non-SVE Cortex-A53 backend configuration. Risks are deliberate approximation: comments explicitly note forwarding-based optimism and median-based vector load modeling, so exact latency/resource behavior is not fully captured. Study notes: unlike A55/A510/A320, this file covers a much smaller instruction override surface and relies more on generic `WriteRes` plus a few targeted `InstRW` overrides.
