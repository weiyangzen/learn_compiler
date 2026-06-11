# Research: sources/llvm-project/clang/lib/CIR/Lowering/CIRPasses.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Lowering/CIRPasses.cpp`
- Purpose: defines the frontend-facing CIR pass pipeline and a helper to populate pre-lowering cleanup passes.
- Important symbols/configuration: `runCIRToCIRPasses` builds a `PassManager` with `createCIRCanonicalizePass`, optional `createCIRSimplifyPass`, optional `createIdiomRecognizerPass`, then `createTargetLoweringPass`, `createCXXABILoweringPass`, and `createLoweringPreparePass`; `populateCIRPreLoweringPasses` adds hoist/CFG/EH/goto passes.
- Dependencies/integration: called from `CIRGenAction` after CIR generation; this is the canonical ordering of CIR-to-CIR lowering before direct LLVM lowering.
- Risks: pass ordering is semantically important, especially target lowering before ABI lowering before prepare-lowering; failures bubble back directly to the frontend.
- Study notes: this file is the best concise map of the intended CIR lowering pipeline.
