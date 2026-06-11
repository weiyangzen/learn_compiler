# Research: sources/llvm-project/clang/test/CodeGen/gcc_struct-msvc-todo-1.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/gcc_struct-msvc-todo-1.c`
Purpose: expected-error regression for unsupported Itanium-compatible layout under MS C++ ABI when using `__attribute__((gcc_struct))`. The anonymous struct `t1` is enough to trigger the diagnostic. Dependencies are target triple `x86_64-pc-windows-msvc` and layout-mode validation. Integration role is diagnostics/unsupported-feature coverage; risk is silent acceptance of an ABI mode Clang cannot honor.
