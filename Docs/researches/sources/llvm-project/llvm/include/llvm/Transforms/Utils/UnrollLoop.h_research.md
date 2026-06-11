# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/UnrollLoop.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/UnrollLoop.h`
- Purpose: public interface for loop unrolling utilities; exposes transformation entry points, metadata helpers, cost estimation, and option structs, but not pass policy.
- Important symbols: `LoopUnrollResult`, `UnrollLoopOptions`, `UnrollLoop`, `UnrollRuntimeLoopRemainder`, `UnrollAndJamLoop`, `simplifyLoopAfterUnroll`, `UnrollCostEstimator`, `computeUnrollCount`, `gatherUnrollingPreferences`, `UnrollPragmaInfo`.
- Dependencies/config: tightly coupled to LLVM loop analyses and transforms (`LoopInfo`, `ScalarEvolution`, `DominatorTree`, `AssumptionCache`, `TargetTransformInfo`, `AAResults`, `OptimizationRemarkEmitter`). Metadata keys `llvm.loop.unroll.followup_*` are part of the external IR contract.
- Integration role: central utility layer used by loop-unroll/vectorization passes to decide counts, preserve/update analyses, honor pragmas, and attach/recover loop metadata.
- Risks: API has many booleans and optional outputs, so call-site misuse is easy; behavior depends on correct preservation of `LCSSA`, SCEV invalidation (`ForgetAllSCEV`), and runtime-trip-count settings. `NewLoopsMap` and remainder-loop outputs imply structural CFG mutation that downstream passes must track carefully.
- Study notes: `UnrollCostEstimator` exposes both legality (`canUnroll`) and size heuristics; `canParallelizeReductionWhenUnrolling` hints at interaction between unrolling and reduction parallelization.
