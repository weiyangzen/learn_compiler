# Research: sources/llvm-project/llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp`
- Purpose: implements `SCEVAA`, an alias analysis that reasons about pointer relationships via `ScalarEvolution` instead of ad hoc pointer arithmetic checks.
- Important symbols: `canComputePointerDiff`, `SCEVAAResult::alias`, `SCEVAAResult::GetBaseValue`, `SCEVAAResult::invalidate`, new-PM `SCEVAA::run`, legacy `SCEVAAWrapperPass`.
- Dependencies/configuration: built on `ScalarEvolution`, `SCEV` node kinds (`SCEVAddRecExpr`, `SCEVAddExpr`, `SCEVUnknown`), `MemoryLocation`, `AAQueryInfo`, and legacy pass initialization macros.
- Integration role: plugs into LLVM AA chains to prove `MustAlias` on identical SCEVs and `NoAlias` when SCEV range info proves non-overlap; falls back to recursive base-object alias queries and finally `MayAlias`.
- Risks: correctness assumes SCEV base discovery does not model `inttoptr`/`ptrtoint` as underlying objects; size handling uses `UnknownSize` conservatively; pointer-difference proof relies on unsigned range reasoning, so missed folds degrade precision rather than soundness.
- Study notes: follow the two subtraction directions (`BS-AS` then `AS-BS`) and the `ptrtoint` conversion path, because that is the core precision trick.
