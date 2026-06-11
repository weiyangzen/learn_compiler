# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SizeOpts.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SizeOpts.h`
Purpose: shared profile-guided size-optimization policy helpers. Important symbols: multiple extern `cl::opt`s controlling PGSO behavior, `PGSOQueryType`, helper `isPGSOColdCodeOnly`, templates `shouldFuncOptimizeForSizeImpl` / `shouldOptimizeForSizeImpl`, and exported overloads for `Function` and `BasicBlock`. Dependencies center on `ProfileSummaryInfo`, `BlockFrequencyInfo`, and profile kind distinctions. Study note: the policy explicitly treats instrumentation PGO, full sample PGO, and partial sample PGO differently.
