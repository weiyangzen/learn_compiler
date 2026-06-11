# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedCyclone.td

Source group: `group-006413-47991ab5ee82`
Grouped report: `Docs/researches/groups/group-006413-47991ab5ee82_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedCyclone.td`
- Purpose: implements the complete Cyclone scheduling model and cost heuristics for AArch64, with comments tied closely to sections of Apple’s tuning guide.
- Important configuration: `CycloneModel` uses `IssueWidth = 6`, `MicroOpBufferSize = 192`, `LoadLatency = 4`, `MispredictPenalty = 16`, and `CompleteModel = 1`. Unsupported ISA sets are built from `SVEUnsupported.F`, `PAUnsupported.F`, `SMEUnsupported.F`, plus `HasMTE`, `HasCSSC`, `HasMOPS`, `HasMOPS_GO`.
- Resource model: defines a hierarchical pipeline layout: integer pipes (`CyUnitI`, `CyUnitB`, `CyUnitBR`, `CyUnitIS`, `CyUnitIM`, `CyUnitID`, `CyUnitIntDiv`), load/store (`CyUnitLS`), and FP/vector (`CyUnitV`, `CyUnitVM`, `CyUnitVD`, `CyUnitVC`, `CyUnitFloatDiv`). `Super` links capture shared pipe ownership.
- Key symbols: `WriteX` models zero-cost nop-like moves; `WriteImmZ`, `WriteMov`, `CyWriteLDIdx`, `CyWriteSTIdx`, and `CyReadAdrBase` are predicate-driven variants that special-case zero idioms, register copies, and scaled indexed addressing. Longer-latency helpers like `CyWriteV3`..`CyWriteV6`, `CyWriteVMul`, `CyWriteSMul`, and `CyWriteDMul` structure the vector model.
- Dependencies: depends on backend predicates such as `TII->isGPRZero(*MI)`, `TII->isGPRCopy(*MI)`, `TII->isFPRCopy(*MI)`, and `ScaledIdxPred`, plus the standard AArch64 abstract write/read classes and LLVM scheduler/TableGen infrastructure.
- Integration role: bridges generic AArch64 scheduling types to Cyclone-specific latencies and ports, then overrides many exact instructions and vector load/store element forms with `InstRW` patterns. It is both a scheduling model and a repository of microarchitectural exceptions, especially around copies, paired loads/stores, and vector element operations.
- Risks: comments explicitly note TODOs and approximations, including missing zero-cycle FP-zero modeling and unspecialized 64-bit divide/sqrt variants; many vector element patterns depend on careful operand-order/resource sequencing, so future mnemonic churn can silently desynchronize this file from generated instruction names.
- Study notes: this file is comparatively structured. Start with the move/arithmetic/load-store sections, then the vector unit section, then the long element load/store tables. The comments are unusually strong guides to intent and often explain why a resource tuple looks non-obvious.
