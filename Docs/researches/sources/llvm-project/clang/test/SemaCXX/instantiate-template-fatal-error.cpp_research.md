# Research: sources/llvm-project/clang/test/SemaCXX/instantiate-template-fatal-error.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/instantiate-template-fatal-error.cpp`
Purpose: ensures a fatal diagnostic inside a template instantiation (`-Wold-style-cast` promoted to fatal) does not cause secondary issues. Symbols/config: `foo0`, templates `S1`/`S2`, and `foo1` instantiating `S2<int>::m1`. Dependencies/integration: warning-to-error control during template instantiation is the main target. Risks/study: because warnings are fatal, later template work should stop cleanly.
