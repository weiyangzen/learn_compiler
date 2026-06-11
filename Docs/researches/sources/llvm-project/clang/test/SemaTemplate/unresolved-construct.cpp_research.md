# Research: sources/llvm-project/clang/test/SemaTemplate/unresolved-construct.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/unresolved-construct.cpp`
Purpose: regression that unresolved dependent constructs around move assignment and function templates should parse and type-check without diagnostics. Symbols are movable class `A` and template `f(T)` assigning `a = f(t)`. Integration role is preventing crashes/misparses in dependent return-expression handling.
