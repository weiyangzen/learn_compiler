# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedExynosM3.td

Source group: `group-006413-47991ab5ee82`
Grouped report: `Docs/researches/groups/group-006413-47991ab5ee82_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedExynosM3.td`
- Purpose: provides a complete AArch64 scheduler model for Samsung Exynos M3, with a coarse model first and a finer-grained override layer afterward.
- Important configuration: `ExynosM3Model` sets `IssueWidth = 6`, `MicroOpBufferSize = 228`, `LoopMicroOpBufferSize = 40`, `LoadLatency = 4`, `MispredictPenalty = 16`, and `CompleteModel = 1`. Unsupported features exclude SVE, pointer auth, SME, MTE, CSSC, and MOPS variants via concatenated predicate lists.
- Resource model: models 12 pipelines/resources: integer (`M3UnitA`, `M3UnitC`, `M3UnitD`, `M3UnitB`, `M3UnitL`, `M3UnitS`) plus three FP/vector pipes with nested units for FMAC/FADD/FCVT/div/sqrt/store/vector ALU/crypto/mul/shift/shuffle. `ProcResGroup`s such as `M3UnitALU`, `M3UnitFMAC`, `M3UnitNALU`, and `M3UnitNSHF` provide grouped allocation targets.
- Key symbols: coarse write classes (`M3WriteA1`, `M3WriteL4`, `M3WriteS1`, `M3WriteFMAC4`, etc.) encode common patterns; predicate-driven variants like `M3WriteAU`, `M3WriteAV`, `M3WriteAW`, `M3WriteAX`, `M3WriteAY`, `M3WriteLX`, `M3WriteLY`, and `M3WriteSY` capture copy/zero idioms, arithmetic/logical simplifications, ROR idioms, and scaled-index addressing. The later `M3WriteNEON*` families specialize SIMD/FP behavior.
- Dependencies: relies on many backend predicates defined elsewhere (`IsCopyIdiomPred`, `ExynosArithPred`, `ExynosLogicPred`, `IsZeroIdiomPred`, `ExynosScaledIdxPred`, `ExynosFPPred`) and on common AArch64 scheduling aliases.
- Integration role: the first half establishes default mappings for generic write/read kinds and broad instruction classes; the second half selectively refines branch, FP, ASIMD, crypto, and element load/store timing with exact `InstRW` matches. This two-level organization makes the file both a baseline model and a patch table for hotspots.
- Risks: the model mixes `NumMicroOps`, `ReleaseAtCycles`, and predicate-selected write forms extensively, so small predicate mistakes can mis-model many instructions; several comments admit coarse forwarding or missing detail (`TODO: Add FP register forwarding rules`, `TODO` on 32-bit multiply forwarding), which signals known fidelity gaps.
- Study notes: treat the file as two schedulers stacked together. First understand the coarse aliases and generic forwarding; then read the fine-grained `M3WriteNEON*`/FP/ASIMD overrides as corrections for performance-critical instructions and structured memory ops.
