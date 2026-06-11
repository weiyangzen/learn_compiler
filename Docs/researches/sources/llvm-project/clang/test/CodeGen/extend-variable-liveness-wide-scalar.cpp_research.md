# Research: sources/llvm-project/clang/test/CodeGen/extend-variable-liveness-wide-scalar.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/extend-variable-liveness-wide-scalar.cpp`
Purpose: verifies fake-use support for wide scalar `__int128` parameters. `foo(__int128)` just calls `bar()`, and the key integration point is that `llvm.fake.use(i128 ...)` is emitted without narrowing.
