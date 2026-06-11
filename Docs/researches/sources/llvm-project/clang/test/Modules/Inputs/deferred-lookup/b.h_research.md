# Research: sources/llvm-project/clang/test/Modules/Inputs/deferred-lookup/b.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/deferred-lookup/b.h`
Defines template `N::A` with friend `f(A)`, repeats `f(int)`, includes `a.h`, and inline `g()` calling `f(N::A<int>())`. Role is deferred ADL/friend lookup regression. Risk/study: friend should participate after merging.
