# Research: sources/llvm-project/llvm/lib/Passes/PassRegistry.def

Source group: `group-006374-328eb8cc4c6e`
Grouped report: `Docs/researches/groups/group-006374-328eb8cc4c6e_research.md`

## `sources/llvm-project/llvm/lib/Passes/PassRegistry.def`
- Purpose: X-macro registry for new-pass-manager analyses, passes, parameterized passes, and callback pseudo-passes. It is the canonical textual pipeline name map.
- Important symbols/configuration: macro groups `MODULE_ANALYSIS`, `MODULE_PASS`, `MODULE_PASS_WITH_PARAMS`, `CGSCC_*`, `FUNCTION_*`, `LOOP*`, and callback macros define how includers materialize registries. Aliases like `"default"`, `"thinlto"`, `"lto"`, and `"fatlto-pre-link"` directly call `PassBuilder` pipeline builders after `setupOptionsForPipelineAlias(PTO, ...)`.
- Dependencies: tightly coupled to `PassBuilder`; many entries instantiate passes with `TM`, `PGOOpt`, or `PTO` captured from the including context. Parameter parsers such as `parseSimplifyCFGOptions` and `parseLoopUnrollOptions` are part of the textual pipeline frontend.
- Integration role: this bridges user-facing pipeline strings to concrete pass objects. It also registers analysis names used by debugging/printing and callback entry points like `"peephole-callbacks"` and `"optimizer-last-callbacks"`.
- Risks: because this is macro-expanded in different contexts, errors can be nonlocal and hard to trace. Name stability matters for tooling and tests. Some aliases embed policy choices that must stay aligned with `PassBuilderPipelines.cpp`; drift would create confusing differences between default builders and textual aliases.
- Study notes: read it as a catalog, not procedural logic. Focus first on alias entries near `"default"`/`"thinlto"`/`"lto"` and on parameterized passes, because those explain how `opt -passes=` strings map to the builders in `PassBuilderPipelines.cpp`.
