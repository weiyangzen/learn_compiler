# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedThunderX2T99.td

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedThunderX2T99.td`
- Purpose: defines the ThunderX2 T99 scheduling model, described as based on Broadcom Vulcan, for a wider out-of-order AArch64 core.
- Important symbols/config:
  - `ThunderX2T99Model`: `IssueWidth=4`, `MicroOpBufferSize=180`, `LoopMicroOpBufferSize=128`, `LoadLatency=4`, `MispredictPenalty=12`, `PostRAScheduler=1`, `CompleteModel=1`, `FullInstRWOverlapCheck=0`.
  - Issue-port model: `THX2T99P0..P5` with grouped functional units like `THX2T99I012`, `THX2T99F01`, `THX2T99LS01`, `THX2T99SD`, `THX2T99I2`.
  - A large set of reusable `THX2T99Write_*` write bundles encode combined latency, micro-op count, and sometimes `ReleaseAtCycles`.
  - `SchedWriteVariant` for `WriteLDIdx` uses `ScaledIdxPred` to distinguish scaled and non-scaled register-offset loads.
  - Atomic/LSE ops are explicitly modeled at the bottom with differentiated latencies (`CAS*`, `LDADD*`, `SWP*`, etc.).
- Dependencies/integration:
  - Depends on generic schedule classes from `AArch64Schedule.td` and scheduler predicates such as `ScaledIdxPred`.
  - This file is broad: it covers branches, integer ALU, FP, SIMD, loads/stores, prefetch, and atomics, so it is close to a complete subtarget scheduling description.
- Risks:
  - `FullInstRWOverlapCheck=0` plus the huge number of `InstRW` entries increases the chance of overlap mistakes.
  - There are visible duplicate-looking mappings (for example repeated `LDPDpre` groups and duplicate `LDRBroW` entry); they may be intentional for variant coverage, but they are easy maintenance hazards.
  - Some comments and commented-out `InstRW` lines show the model evolved via approximation or simplification.
- Study notes:
  - This file is structurally useful as the “full” ThunderX-style model: port groups first, generic write aliases second, then instruction families.
  - Compare its LS/I/F combined resource patterns with ThunderX3 to see how Marvell revised the same family.
