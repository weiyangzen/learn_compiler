# Research: sources/llvm-project/llvm/include/llvm/Analysis/BlockFrequencyInfoImpl.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/BlockFrequencyInfoImpl.h`
- Purpose: shared implementation of LLVM IR and Machine IR block-frequency analysis. It models control-flow execution as mass propagation plus loop scaling, then converts results into `BlockFrequency`/profile counts.
- Important symbols/config: `bfi_detail::BlockMass` (saturating fixed-point mass in `[0,1]`), `BlockFrequencyInfoImplBase` storage (`Freqs`, `Working`, `Loops`, `IsIrrLoopHeader`), `LoopData`/`WorkingData` packaging state, `Distribution`/`Weight` successor weighting, and CLI knobs `UseIterativeBFIInference`, `IterativeBFIMaxIterationsPerBlock`, `IterativeBFIPrecision`, `CheckBFIUnknownBlockQueries`.
- Dependencies/integration: consumes `BranchProbabilityInfo` and `LoopInfo`/`MachineLoopInfo`; uses `GraphTraits` numbering, `ScaledNumber`, and optional IR metadata `getIrrLoopHeaderWeight()`. `calculate()` is the top-level pipeline: RPOT init, loop init, loop mass, function mass, unwrap, optional iterative fixup, finalize.
- Risks: irreducible CFG handling is explicitly approximate and may fall back to iterative stationary-point inference; correctness depends on stable block numbering epochs; new blocks after analysis are handled specially in `setBlockFreq`, so stale queries/mutations are a sharp edge.
- Study notes: focus on the two phases: structural packaging (`initializeRPOT`, `initializeLoops`, `packageLoop`) and numeric propagation (`propagateMassToSuccessors`, `distributeMass`, `computeLoopScale`). The long file comment is effectively the algorithm spec.
