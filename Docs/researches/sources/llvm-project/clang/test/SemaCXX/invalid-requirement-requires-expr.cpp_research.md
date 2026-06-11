# Research: sources/llvm-project/clang/test/SemaCXX/invalid-requirement-requires-expr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-requirement-requires-expr.cpp`
Purpose: ensures recursive template instantiation inside a `requires` nested requirement produces bounded diagnostics rather than crashing or infinitely recursing. Symbols/config: template `A<x>::far()`, friend access through `B`, and `requires A<x-1>::far();`. Dependencies/integration: explicit `-ftemplate-depth=5` and backtrace-limit settings are part of the test contract. Risks/study: good reference for how Clang truncates recursive template notes inside requires-expressions.
