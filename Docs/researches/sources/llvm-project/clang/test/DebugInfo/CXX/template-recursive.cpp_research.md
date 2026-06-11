# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-recursive.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-recursive.cpp`
Smoke test for recursive template/inheritance patterns (`foo<void>`, `bar`, `filters`) that previously crashed debug emission. No semantic assertions beyond successful output; its integration role is stability against recursive type graphs.
