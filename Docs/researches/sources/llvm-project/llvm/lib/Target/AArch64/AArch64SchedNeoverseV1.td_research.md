# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV1.td

Source group: `group-006416-520b6f06a7f9`
Grouped report: `Docs/researches/groups/group-006416-520b6f06a7f9_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV1.td`
Purpose: defines the complete LLVM `SchedMachineModel` for Arm Neoverse V1 in the AArch64 backend. It encodes issue width, ROB/load/mispredict parameters, execution resources, forwarding rules, and per-instruction scheduling bindings via `InstRW`, `SchedAlias`, `SchedWriteRes`, and `SchedReadAdvance`.

Important symbols/configuration:
- `NeoverseV1Model`: `IssueWidth = 8`, `MicroOpBufferSize = 256`, `LoadLatency = 4`, `MispredictPenalty = 11`, `LoopMicroOpBufferSize = 16`, `CompleteModel = 1`.
- `UnsupportedFeatures`: concatenates `SVE2Unsupported.F`, `SMEUnsupported.F`, and feature predicates such as `HasMTE`, `HasCPA`, `HasCSSC`, `HasMOPS`, `HasMOPS_GO`.
- Resource graph: branch (`V1UnitB`), integer single-cycle/multicycle (`V1UnitS`, `V1UnitM0`, `V1UnitM1`), load/store (`V1UnitL01`, `V1UnitL2`, `V1UnitD`), FP/ASIMD (`V1UnitV0..V1UnitV3`), flags (`V1UnitFlg`), plus grouped resources like `V1UnitI`, `V1UnitL`, `V1UnitV01`, `V1UnitV02`, `V1UnitV13`.
- Large library of generic write types (`V1Write_*`) parameterized by latency, uop count, and sometimes `ReleaseAtCycles`; these are reused across scalar, ASIMD, crypto, and SVE instruction families.
- Forwarding-specific defs such as `V1Wr_IM`, `V1Wr_FMA`, `V1Wr_VDOT`, `V1Wr_ZFMA`, `V1Wr_ZBFMMA` and matching `V1Rd_*` read advances model producer-consumer shortcuts.

Dependencies:
- Relies on LLVM TableGen scheduling infrastructure: `SchedMachineModel`, `ProcResource`, `ProcResGroup`, `ReadAdvance`, `WriteRes`, `SchedWriteRes`, `SchedWriteVariant`, `SchedReadAdvance`, `InstRW`, `SchedAlias`.
- Depends on external AArch64 scheduling predicates and write/read classes visible only by name here, e.g. `ReadI`, `WriteBr`, `WriteFMul`, `NoSchedPred`, `NeoverseZeroMove`, `IsCheapLSL`, `IsRORImmIdiomPred`, `NeoverseMULIdiomPred`.

Integration role:
- This file is the Neoverse V1 microarchitecture-specific scheduling layer that maps AArch64 opcodes/regex groups onto backend cost/resource models.
- It affects machine scheduling, hazard modeling, latency estimation, and tools that consume LLVM scheduling metadata.

Risks:
- Heavy use of `instregex` makes coverage and naming drift easy to miss when new opcodes are added or renamed.
- Several comments say values are empirical or copied from other cores; those are maintenance hotspots if silicon behavior or LLVM expectations change.
- Long `SchedWriteRes` matrices for SVE/ASIMD loads/stores are easy to mis-specify, especially `NumMicroOps` and `ReleaseAtCycles`.
- Unsupported feature gating is centralized here; feature-set evolution can silently invalidate the model.

Study notes:
- The file is structured by instruction family: scalar integer, FP, ASIMD, crypto, SVE predicate/integer/FP/BF16/load/store.
- For understanding behavior, first read `NeoverseV1Model`, then resource defs/groups, then generic `V1Write_*`, then forwarding defs, then opcode bindings.
- V1 models many special cases with predicate-controlled variants like `V1Write_0or1c_1I`, `V1WriteISReg`, and `V1WriteExtr`; these are the key places where operand form changes latency.
