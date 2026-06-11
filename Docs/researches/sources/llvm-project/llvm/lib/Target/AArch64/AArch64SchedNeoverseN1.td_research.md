# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseN1.td

Source group: `group-006415-4dcfeff8f0e3`
Grouped report: `Docs/researches/groups/group-006415-4dcfeff8f0e3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseN1.td`
- Purpose: complete TableGen scheduling model for Arm Neoverse N1. It fixes machine-level issue width/buffer/latency parameters, declares execution resources, and maps generic AArch64 `Write*`/`Read*` classes plus concrete opcodes/regex groups to Neoverse-N1 latencies and port usage.
- Important configuration: `NeoverseN1Model` sets `IssueWidth=3`, `MicroOpBufferSize=128`, `LoadLatency=4`, `MispredictPenalty=11`, `LoopMicroOpBufferSize=16`, `CompleteModel=1`. `UnsupportedFeatures` explicitly excludes PA/SME/SVE plus `HasMTE`, `HasCSSC`, `HasMOPS`, `HasMOPS_GO`.
- Resource model: ports are split into branch (`N1UnitB`), integer single-cycle (`N1UnitS`), integer multicycle (`N1UnitM`), load/store address (`N1UnitL`), store-data (`N1UnitD`), and two FP/ASIMD pipes (`N1UnitV0/V1`), with grouped aliases `N1UnitI` and `N1UnitV`.
- Key symbols: the file is dominated by reusable `N1Write_*` templates describing latency, micro-op count, and sometimes `ReleaseAtCycles`; `SchedWriteVariant` selectors such as `N1WriteISReg` and `N1WriteExtr`; forwarding pairs like `N1Wr_IM32`/`N1Rd_IMA`, `N1Wr_FMA`/`N1Rd_FMA`, `N1Wr_VFMA`/`N1Rd_VFMA`.
- Dependencies: relies on LLVM TableGen scheduling primitives (`SchedMachineModel`, `ProcResource`, `ProcResGroup`, `SchedAlias`, `InstRW`, `SchedWriteVariant`, `SchedReadAdvance`), generic AArch64 scheduler tokens (`WriteI`, `WriteLD`, `ReadIM`, `WriteFMul`, etc.), and predicate hooks such as `IsCheapLSL` and `IsRORImmIdiomPred`.
- Integration role: this is the backend’s Neoverse-N1 performance contract. Instruction selection/legalization produce generic AArch64 instructions; the machine scheduler and itinerary consumers use these aliases and regex matches to estimate latency/throughput and reorder code accordingly.
- Coverage notes: scalar integer, load/store, FP, ASIMD, AES/SHA/CRC are modeled in detail. There is no SVE scheduling section here, consistent with `SVEUnsupported`.
- Risks: many top-level constants are annotated as “copied” from other cores or “optimistic”; some behaviors are encoded through broad `instregex` buckets, so mnemonic churn can silently deschedule ops; missing forwarding defaults are intentionally pessimistic; unsupported features list must stay in sync with subtarget feature growth.
- Study notes: start from `NeoverseN1Model`, then skim `N1Write_*` families to understand the naming scheme (`latency` + resource shape), then read alias blocks in order: branches, scalar ALU, memory, FP, ASIMD, crypto. The forwarded `Wr/Rd` pairs are the high-signal part for dependency timing.
