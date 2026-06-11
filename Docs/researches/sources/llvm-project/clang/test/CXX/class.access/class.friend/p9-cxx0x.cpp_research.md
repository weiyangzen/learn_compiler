# Research: sources/llvm-project/clang/test/CXX/class.access/class.friend/p9-cxx0x.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p9-cxx0x.cpp`
- Purpose: ensures the entity named in a friend declaration must itself be accessible from the containing class scope.
- Key symbols: `test0`..`test7` progress from simple private member friend failures to dependent and dependently-scoped successes/failures.
- Dependencies / role / risks: C++11 template-heavy access regression. Key risk is deferring diagnostics correctly until instantiation when dependence is involved.
