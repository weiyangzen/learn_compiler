# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-limit.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-limit.cpp`
Checks that limited debug info still forms the correct pointer base type for `TC<int>`. This is a small pruning-consistency test: template instantiation identity must survive even when debug info is reduced.
