# Research: sources/llvm-project/clang/test/SemaCXX/no-warn-consumed-analysis.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-warn-consumed-analysis.cpp`
Smoke test that `-Wconsumed` emits nothing on simple inheritance / return-by-value code. Symbols `foo` / `bar` / `baz` are deliberately inert. Integration is warning suppression / false-positive guard for consumed-state analysis.
