# Research: sources/llvm-project/clang/test/PCH/cxx2a-defaulted-comparison.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx2a-defaulted-comparison.cpp`
Purpose: regression ensuring `DefaultedOrDeletedInfo` for synthesized comparisons survives PCH. Important symbols are local `std::strong_ordering`, `LookupContext::N::f<T>()` defining local operators and defaulted `<=>` in `B`, and later deleted external operators in `M` with `bool cmp = N::f<A>() < N::f<A>();`. Dependencies/integration: defaulted comparison generation, hidden friends/local operators, and rewritten comparison selection after import. Risk/study note: explicitly targets stored metadata, not just surface syntax.
