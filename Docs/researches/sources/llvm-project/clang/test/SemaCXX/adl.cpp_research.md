# Research: sources/llvm-project/clang/test/SemaCXX/adl.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/adl.cpp`
Purpose: regression coverage for argument-dependent lookup in edge cases. `PR40329` checks that searching associated classes for `B::E` does not prematurely mark `B` visited and miss `A`’s friend `operator->*`; `ForwardDecl` checks friend operator lookup through a forward-declared class. Integration role is ADL set construction; risk is traversal-order bugs causing hidden friend lookup regressions.
