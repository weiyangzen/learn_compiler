# Research: sources/llvm-project/clang/test/Parser/cxx2b-lambdas.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2b-lambdas.cpp`
- Purpose: broad C++23 lambda grammar suite covering omitted parameter clauses, `static`, `consteval`, requires-clauses, duplicate specifiers, capture bans on static lambdas, and old-mode behavior.
- Key items: `LL0`..`LL3`, `L0`..`L16`, invalid `XL*`, `static_captures`, constexpr capture tests.
- Role / risks / notes: central reference for post-C++20 lambda syntax changes. Study specifier ordering and the hard rule that static lambdas cannot capture.
