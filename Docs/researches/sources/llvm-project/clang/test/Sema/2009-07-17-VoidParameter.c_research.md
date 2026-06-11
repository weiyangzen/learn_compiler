# Research: sources/llvm-project/clang/test/Sema/2009-07-17-VoidParameter.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Sema/2009-07-17-VoidParameter.c`
Purpose: checks rejection of a function parameter declared with typedef’d `void` type. Important symbol is `void (*func_ptr)(vt my_vt);` where `vt` aliases `void`. Integration role: parameter type validation in Sema. Study note: very focused regression for typedef-obscured `void`.
