# Research: sources/llvm-project/clang/test/DebugInfo/CXX/use-after-free.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/use-after-free.cpp`
Massive pathological-template smoke test assembled from many nested templates, inheritance patterns, and gtest-like constructs; the only requirement is that limited debug emission does not crash. Its integration role is lifetime/stability coverage during complicated template instantiation and re-entrant type completion.
