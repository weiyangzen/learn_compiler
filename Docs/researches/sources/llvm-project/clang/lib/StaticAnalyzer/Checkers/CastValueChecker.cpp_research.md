# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CastValueChecker.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CastValueChecker.cpp`
- Purpose: model LLVM/Clang-style custom RTTI helpers such as `llvm::cast`, `dyn_cast`, `cast_or_null`, `dyn_cast_or_null`, `llvm::isa`, `isa_and_nonnull`, and Clang `castAs`/`getAs`.
- Important symbols/config: `CastValueChecker` uses `eval::Call` plus `check::DeadSymbols`. `CDM` maps known helper names to callback/kind pairs. The checker relies on analyzer dynamic-cast metadata via `getDynamicCastInfo`, `setDynamicTypeAndCastInfo`, and `removeDeadCasts`.
- Dependencies: `CallDescriptionMap`, call-event typing, `DynamicType.h`, template-specialization introspection, and note tags to explain cast assumptions.
- Integration role: injects symbolic branches for successful/failed casts and `isa` truth values, improving precision for codebases using custom RTTI instead of C++ RTTI. It also prunes infeasible states when prior cast information contradicts the current branch.
- Risks: file-level TODOs matter: only one successful cast relation is modeled strongly, and the checker does not reconcile multiple likely dynamic types. Coverage is limited to hardcoded helper names/signatures. If call signatures differ or template metadata is unavailable, it bails out.
- Study notes: `addCastTransition` and `addInstanceOfTransition` are the core engines. The checker’s value is mostly in state enrichment and path splitting, not user-facing diagnostics.
