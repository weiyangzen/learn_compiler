# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedAmpere1.td

Source group: `group-006411-578c4e58d150`
Grouped report: `Docs/researches/groups/group-006411-578c4e58d150_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedAmpere1.td`
- Purpose: Ampere-1 scheduling/cost model for the AArch64 backend. It is explicitly described as supporting instruction scheduling and “other instruction cost heuristics,” but it is not marked complete.
- Core configuration: `Ampere1Model` sets `IssueWidth=4`, `MicroOpBufferSize=192`, `LoadLatency=4`, `MispredictPenalty=10`, `LoopMicroOpBufferSize=32`, and `CompleteModel=0`. Unsupported features include SVE, SME, pointer authentication (`PAUnsupported.F`), and MTE.
- Important symbols: execution resources are organized as integer (`Ampere1UnitA/B/BS`), memory (`L/S`), and FP/vector (`X/Y/Z`) units, with `Ampere1UnitAB` and `Ampere1UnitXY` grouping flexible issue choices. A large library of `Ampere1Write_*` records models common latency/uop shapes. `Ampere1Write_Arith` and `Ampere1Write_ArithFlagsetting` are `SchedWriteVariant`s keyed by `RegExtendedPred` and `IsCheapLSL`.
- Dependencies: depends on standard LLVM TableGen scheduler constructs plus AArch64 predicates and opcode names. The file assumes generic write/read classes from the target (`WriteI`, `WriteLDIdx`, `WriteFCvt`, `WriteVLD`, etc.) and then specializes them with `InstRW` regexes.
- Integration role: the file first maps coarse generic AArch64 write classes to Ampere-1 resources, then specializes many instruction families: crypto, FP/ASIMD loads/stores, scalar FP, integer ALU/load/store, pointer-auth opcodes, and vector integer miscellany. It covers NEON/ASIMD extensively but omits SVE by feature policy.
- Risks: `CompleteModel=0` means scheduling is intentionally partial/coarse. There are visible oddities such as duplicated `PRFUMi` in one `InstRW` list and scheduling entries for pointer-auth instructions even though the model marks PA unsupported, which is a maintenance smell. Regex-heavy matching can also accidentally overlap or miss renamed opcodes.
- Study notes: the best entry points are the resource comment block, the coarse `WriteRes` aliases, then the `InstRW` specializations. Comparing `Ampere1Write_*` latencies against Ampere-1B highlights where Ampere-1B tightens load, FP, and divide costs.
