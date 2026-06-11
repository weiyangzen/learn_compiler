# Research: sources/llvm-project/clang/test/DebugInfo/CXX/var-template-partial.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/var-template-partial.cpp`
Checks that an instantiated variable template from a partial specialization (`is_same_v<int,int>`) still reports template parameters using the primary template’s parameter names (`LHS`, `RHS`). This guards canonical-parameter naming in debug metadata for specialized variable templates.
