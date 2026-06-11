# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV2.td

Source group: `group-006416-520b6f06a7f9`
Grouped report: `Docs/researches/groups/group-006416-520b6f06a7f9_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV2.td`
Purpose: defines the LLVM scheduling model for Arm Neoverse V2, again as a full AArch64 backend TableGen schedule description. Compared with V1, it uses a different pipeline/resource decomposition and more predicate-controlled variants, especially for SVE-heavy behavior.

Important symbols/configuration:
- `NeoverseV2Model`: `IssueWidth = 6`, `MicroOpBufferSize = 320`, `LoadLatency = 4`, `MispredictPenalty = 10`, `LoopMicroOpBufferSize = 16`, `CompleteModel = 1`.
- `UnsupportedFeatures`: `SMEUnsupported.F` plus predicates like `HasSVE2p1`, `HasSVEB16B16`, `HasCPA`, `HasCSSC`, `HasMOPS`, `HasMOPS_GO`.
- Resource model is more granular: four single-cycle integer pipes (`V2UnitS0..S3`), two mixed integer multicycle pipes (`V2UnitM0/M1`), four FP/ASIMD pipes (`V2UnitV0..V3`), load/store/data/flags, plus groups such as `V2UnitR`, `V2UnitF`, `V2UnitI`, `V2UnitV23`.
- Generic write library (`V2Write_*`) is extensive and often encodes explicit `NumMicroOps` and `ReleaseAtCycles`; V2 also introduces a dedicated “long resource cycles” block (`V2Write_*rc`) for divide/sqrt style occupancy modeling.
- Predicate-driven write variants are richer than V1: `V2Write_ArithI`, `V2Write_Logical`, `V2Write_LdrHQ`, `V2Write_StrHQ`, `V2Write_2or3c_1M`, `V2Write_IncDec`, etc.
- Forwarding defs cover scalar, ASIMD, SVE, BF16, complex arithmetic, and matrix ops: `V2Wr_IMUL`, `V2Wr_VMAH`, `V2Wr_ZCMABHS`, `V2Wr_ZMASQ*`, `V2Wr_ZBFMMA`, with paired `V2Rd_*`.

Dependencies:
- Same LLVM TableGen scheduling primitives as V1.
- Depends on external scheduler predicates/classes by name, including `IsCheapLSL`, `NeoverseHQForm`, `NeoversePdIsPg`, `NeoverseCheapIncDec`, `IsReg3ZeroPred`, `WriteFMul`, `ReadIM`, `WriteBr`, etc.

Integration role:
- Supplies the backend’s Neoverse V2-specific scheduler costs and resource usage for scalar AArch64, ASIMD, crypto, MTE/tag ops, and extensive SVE/SVE2-style instruction groups visible in this file.
- This is the architecture tuning layer LLVM uses when targeting Neoverse V2 for scheduling and analysis.

Risks:
- The file contains multiple “NOTE/FIXME/not specified in the SOG” comments; those are explicit uncertainty points.
- Many V2 decisions hinge on subtle predicates (`PdIsPg`, HQ form, zero-move, cheap inc/dec); wrong predicate wiring elsewhere would distort timing here.
- Regex-driven instruction grouping remains a maintenance risk, especially with the wider SVE opcode surface.
- Release-cycle modeling is more detailed than V1, which improves fidelity but also increases the chance of stale or inconsistent occupancy data.

Study notes:
- Read in this order: machine model, resource units/groups, generic write types, predicate variants, forwarding defs, long-resource-cycle defs, then instruction-family bindings.
- V2 emphasizes SVE/SVE crypto and structured load/store throughput modeling much more explicitly than scalar-only areas.
- The main conceptual difference from V1 is not just latencies, but the finer-grained port taxonomy and heavier use of variant scheduling forms to model operand/form-sensitive behavior.
