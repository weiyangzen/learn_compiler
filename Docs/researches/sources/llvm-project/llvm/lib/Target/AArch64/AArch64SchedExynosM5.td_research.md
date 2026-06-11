# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedExynosM5.td

Source group: `group-006414-eaf3aed2c368`
Grouped report: `Docs/researches/groups/group-006414-eaf3aed2c368_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedExynosM5.td`
- Purpose: complete AArch64 scheduling model for Samsung Exynos M5, covering machine-level capacities, resource classes, coarse aliases, and a very large fine-grained `InstRW` mapping.
- Important symbols/configuration: `ExynosM5Model` sets `IssueWidth = 6`, `MicroOpBufferSize = 228`, `LoopMicroOpBufferSize = 60`, `LoadLatency = 4`, `MispredictPenalty = 15`, `CompleteModel = 1`, and disables SVE/PA/SME plus `HasMTE/HasCSSC/HasMOPS/HasMOPS_GO`.
- Important symbols/configuration: resource graph is hierarchical and wide: integer units (`M5UnitA/C/D/E/F/B`), load/store pipes (`M5UnitL0/L1`, `M5UnitS0/S1`, `M5PipeLS`), three FP/vector pipes (`M5PipeF0/F1/F2`) with grouped aliases like `M5UnitFMAC`, `M5UnitFADD`, `M5UnitNALU`, `M5UnitNDOT`, `M5UnitNSHF`.
- Dependencies: relies on target-wide scheduler infrastructure and external predicates/types such as `SVEUnsupported`, `PAUnsupported`, `SMEUnsupported`, `ExynosArithPred`, `ExynosLogicExPred`, `ExynosScaledIdxPred`, `ExynosQFormPred`, `ExynosFPPred`, `IsCopyIdiomPred`, `WriteLDHi`, `WriteVST`, `ReadDefault`.
- Integration role: this file is self-contained for Exynos M5, from base machine model through `SchedAlias`, `ReadAdvance`, `SchedWriteVariant`, `SchedReadVariant`, and exhaustive `InstRW` regex/instr lists for scalar, FP, NEON/ASIMD, loads/stores, atomics, crypto, and CRC.
- Risks: many schedule decisions are predicate-driven, so correctness depends on external predicate semantics; several entries encode serialized behavior via `ReleaseAtCycles`; there is at least one known workaround (`FIXME: M5WriteAX crashes TableGen`) and several complex regex groups where omissions or overlaps would be hard to spot.
- Study notes: read this in layers: model constants, `ProcResource` topology, reusable `M5Write*` building blocks, coarse aliases, then fine `InstRW`; `M5Write*` names generally encode latency/resource shape, and the `SchedWriteVariant` entries are key for idiom-sensitive fast paths like copies, zero idioms, scaled addressing, and rotate-immediate cases.
