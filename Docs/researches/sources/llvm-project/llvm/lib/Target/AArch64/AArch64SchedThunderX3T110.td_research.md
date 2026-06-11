# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedThunderX3T110.td

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedThunderX3T110.td`
- Purpose: defines the Marvell ThunderX3 T110 scheduling model, a newer and richer ThunderX-family out-of-order machine with more ports and explicit PAC/exclusive-memory coverage.
- Important symbols/config:
  - `ThunderX3T110Model`: `IssueWidth=4`, `MicroOpBufferSize=70`, `LoopMicroOpBufferSize=128`, `LoadLatency=4`, `MispredictPenalty=12`, `PostRAScheduler=1`, `CompleteModel=1`, `FullInstRWOverlapCheck=0`.
  - Port layout is larger than TX2: integer ports `P0..P3`, LS `P4/P5`, FP/SIMD/Crypto `P6..P9`, separate store-data `SD0`.
  - Functional groups include `THX3T110I0123`, `THX3T110FP0123`, `THX3T110FP23`, `THX3T110LS`, `THX3T110SD`.
  - Extensive reusable `THX3T110Write_*` aliases model composite resources for scalar, FP, SIMD, LS, store-data, atomics, and PAC.
  - `WriteLDIdx` again uses a `SchedWriteVariant` keyed by `ScaledIdxPred`.
  - Later sections explicitly model exclusives (`LDAR*`, `STXR*`) and PAC instructions (`LDRAA`, `BRAA`, `RETAA`, etc.).
- Dependencies/integration:
  - Same integration path as other schedule files: specialization of generic AArch64 scheduler classes via TableGen.
  - Depends on AArch64 instruction names being stable; many `InstRW` mappings are regex-based across scalar, SIMD, crypto, and PAC subsets.
- Risks:
  - Like TX2, overlap checking is disabled, and the file is very large.
  - Some mappings appear redundant or broad (for example multiple regex blocks covering similar SIMD transfer ops), making later edits error-prone.
  - Barrier/exclusive/PAC scheduling is modeled, but only as visible opcode groups; any missing opcode form would silently fall back to generic behavior.
- Study notes:
  - The main architectural difference from TX2 is the wider explicit FP/SIMD port structure and separate store-data modeling.
  - PAC and exclusive-memory handling make this file useful when studying post-v8.1/v8.3 AArch64 scheduling extensions.
