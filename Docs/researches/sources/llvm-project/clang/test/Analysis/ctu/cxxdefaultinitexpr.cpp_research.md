# Research: sources/llvm-project/clang/test/Analysis/ctu/cxxdefaultinitexpr.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/cxxdefaultinitexpr.cpp`
Driver-side CTU regression ensuring `QDomElementPrivate::importee()` can be imported from the support TU without crashing. RUN lines build a PCH and externalDefMap, then analyze under naive CTU with no expected diagnostics.
