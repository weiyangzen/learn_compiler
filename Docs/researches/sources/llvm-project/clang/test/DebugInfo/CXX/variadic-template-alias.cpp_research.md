# Research: sources/llvm-project/clang/test/DebugInfo/CXX/variadic-template-alias.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/variadic-template-alias.cpp`
Checks `-gtemplate-alias` on a variadic alias template `A<5,int> = X<int,5>`, especially the parameter-pack representation in `extraData`. It complements `template-alias.cpp` by covering pack-valued alias metadata.
