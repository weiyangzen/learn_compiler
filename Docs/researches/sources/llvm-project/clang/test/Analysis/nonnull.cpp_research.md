# Research: sources/llvm-project/clang/test/Analysis/nonnull.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/nonnull.cpp`
Purpose: checker coverage for GNU `nonnull` attributes in ordinary functions, lambdas, variadics, and parameters beyond the number of provided arguments via defaults. Important symbols are `[[gnu::nonnull]]`, lambda `__attribute__((nonnull))`, variadic template `variadicNonnull`, and `moreParamsThanArgs`; integration role is argument-contract enforcement in modern C++ syntax.
