# Research: sources/llvm-project/clang/test/Refactor/LocalRename/Field.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Refactor/LocalRename/Field.cpp`
Purpose: basic field rename test covering both declaration and constructor initializer use. Important symbol is field `Foo` in class `Baz`; output must rename it to `Bar` in the member initializer list too. Integration role: minimal semantic rename regression. Study note: tiny but checks a common non-token-identical reference form.
