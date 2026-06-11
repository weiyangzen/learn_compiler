# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA64FX.td

Source group: `group-006411-578c4e58d150`
Grouped report: `Docs/researches/groups/group-006411-578c4e58d150_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA64FX.td`
- Purpose: complete TableGen scheduling model for Fujitsu A64FX in the AArch64 backend. It drives post-RA scheduling, hazard/resource modeling, and instruction cost heuristics for scalar A64, ASIMD, and a large set of SVE ops.
- Core configuration: `A64FXModel` sets `IssueWidth=6`, `MicroOpBufferSize=180`, `LoadLatency=5`, `MispredictPenalty=12`, `LoopMicroOpBufferSize=128`, `PostRAScheduler=1`, `CompleteModel=1`, and `FullInstRWOverlapCheck=0`. Unsupported features explicitly exclude SME, SVE subsets, MTE, BF16, PAuth, MOPS, and several newer AArch64 extensions.
- Important symbols: issue ports `A64FXIP*`, grouped as `A64FXGI*`; many custom `SchedWriteRes` records encode latency and `NumMicroOps` for distinct execution shapes, especially loads/stores (`A64FXWrite_LD*`, `A64FXWrite_ST*`), FP/vector ops, crypto, atomics, and SVE reductions. `SchedWriteVariant`/`SchedReadVariant` are used for indexed loads via `ScaledIdxPred`.
- Dependencies: relies on generic LLVM AArch64 scheduling classes and predicates such as `SchedMachineModel`, `ProcResource`, `ProcResGroup`, `InstRW`, `ReadAdvance`, `SchedAlias`, `ScaledIdxPred`, `NoSchedPred`, plus instruction names/regexes defined elsewhere in AArch64 `.td` files.
- Integration role: this is one of the backend’s microarchitecture-specific sched models. Instruction definitions elsewhere name generic write/read classes (`WriteI`, `WriteLD`, `WriteVq`, etc.); this file binds them to A64FX ports and latencies, then overrides many individual mnemonics/regex classes with more detailed timings. The SVE section is notably more explicit than the rest and includes large modeled reductions/divides.
- Risks: the file contains visible duplication in several `InstRW` blocks, especially load/store mappings (`LDP*`, `LDR*`, `STR*`, register-offset loads/stores). With `FullInstRWOverlapCheck=0`, overlapping regex/instruction coverage is easier to miss. Large regex-driven coverage also makes maintenance fragile when mnemonics evolve.
- Study notes: read it in layers: machine model, port topology, reusable write types, then instruction families. Compare scalar `WriteRes<...>` aliases with the later per-instruction overrides to see where the model intentionally deviates from generic AArch64 scheduling.
