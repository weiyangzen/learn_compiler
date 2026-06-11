# Research: sources/llvm-project/clang/test/SemaCXX/using-decl-pr4450.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/using-decl-pr4450.cpp`
- Purpose: smoke test that a namespace-level using-declaration cleanly re-exports a function.
- Important symbols/config: `namespace X { using A::g; }`, then both `A::g()` and `X::g()` are called.
- Dependencies/integration: basic using-decl name injection.
- Risks/study notes: minimal acceptance test.
