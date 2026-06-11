# Research: sources/llvm-project/clang/test/Parser/while-loop-outside-function.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/while-loop-outside-function.cpp`
- Purpose: C++ counterpart for file-scope/class-scope `while` misuse.
- Key details: file-scope `while`, `do`/`while`, and a `while` inside a class body are all rejected; `someFunction` and `some_fn` show legal in-function use.
- Integration/risk/study notes: reinforces declaration-vs-statement boundaries in C++ grammar.
