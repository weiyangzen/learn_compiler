# Research: sources/llvm-project/llvm/include/llvm/Passes/PassBuilder.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/Passes/PassBuilder.h`

- Purpose: declares the new pass manager’s central pipeline-construction, analysis-registration, and textual-pipeline parsing interface.
- Important symbols/config:
  - `PipelineTuningOptions`: knobs like `LoopVectorization`, `SLPVectorization`, `LoopUnrolling`, `UnifiedLTO`, `MergeFunctions`, `InlinerThreshold`, `EagerlyInvalidateAnalyses`, `DevirtualizeSpeculatively`.
  - `PassBuilder`: owns `TargetMachine *TM`, tuning options, optional `PGOOptions`, `PassInstrumentationCallbacks *PIC`, and a VFS handle.
  - Pipeline builders: `buildPerModuleDefaultPipeline`, ThinLTO/LTO prelink and full pipelines, `buildO0DefaultPipeline`, `buildDefaultAAPipeline`.
  - Parsing APIs: `parsePassPipeline(...)`, `parseAAPipeline`, `parseRegAllocFilter`, plus `PipelineElement` as the parsed AST node.
  - Extension-point registration: many `register*EPCallback` methods for inserting passes into default pipelines.
- Dependencies: heavily tied to LLVM IR pass managers, CGSCC, loop and machine pass managers, PGO config, alias analysis, inlining, and VFS. This header is the pass-system integration hub.
- Integration role: external tools, frontends, targets, and plugins use this API to assemble default pipelines, register custom analyses/passes, and extend standard optimizer stages without rewriting the pipeline builder.
- Risks:
  - `O0` is explicitly invalid for many “optimization” builders; callers need to route to `buildO0DefaultPipeline`.
  - Textual pipeline parsing is permissive and adaptor-aware, so subtle nesting mistakes can still parse but run in a different manager context than expected.
  - Large callback surface means extension ordering matters; multiple registrants can interact in non-obvious ways.
- Study notes:
  - `checkParametrizedPassName` and `parsePassParameters` are the core helpers for `<...>` pass syntax.
  - `parseAnalysisUtilityPasses` is a reusable pattern for `require<analysis>` / `invalidate<analysis>` pseudo-passes.
  - No-op pass/analysis types at the end are test scaffolding for parser and pass-manager plumbing.
