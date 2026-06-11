# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/PredicateInfo.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/PredicateInfo.h`
Purpose: declares the PredicateInfo analysis, which rewrites uses into an extended SSA form to encode branch/assume-derived facts sparsely. Important symbols: predicate class hierarchy (`PredicateBase`, `PredicateAssume`, `PredicateBranch`, `PredicateSwitch`, etc.), `PredicateConstraint`, `PredicateInfo`, and printer/verifier passes. Dependencies include `AssumptionCache`, `DominatorTree`, `Function`, comparison instructions, `BumpPtrAllocator`, dense maps, and value handles. Risk/study note: the analysis materially rewrites SSA names to encode path conditions, so consumers must query `getPredicateInfoFor` on renamed values rather than original defs.
