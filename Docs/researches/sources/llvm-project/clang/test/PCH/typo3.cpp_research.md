# Research: sources/llvm-project/clang/test/PCH/typo3.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/typo3.cpp`
Purpose: negative regression ensuring unresolved typo expressions in default member initializers are diagnosed before PCH serialization rather than causing later crashes. `int y = bar;` inside `struct S` should fail while building the PCH. Integration role is pre-serialization validation of typo-correctable expressions.
