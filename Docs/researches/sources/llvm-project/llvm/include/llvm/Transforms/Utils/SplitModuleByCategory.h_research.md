# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SplitModuleByCategory.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SplitModuleByCategory.h`
Purpose: declares a more semantic module splitter driven by entry-point categorization and transitive reachability. Important symbol: `splitModuleTransitiveFromEntryPoints`, which accepts a categorizer from `Function` to optional group ID plus a callback per produced part. Dependencies include `Error`, `function_ref`, `std::optional`, `Module`, and `Function`. Risk/study note: the header explicitly assumes no recursion in the input module for now, which is a strong functional limitation.
