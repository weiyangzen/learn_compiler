# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2c-trivially-relocatable.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2c-trivially-relocatable.cpp`
Purpose: verifies `__builtin_trivially_relocate` lowers to `llvm.memmove` with correct byte counts. Important symbols are `S` and `test(source,dest,count)`; checks cover constant count `1` and variable `count * sizeof(S)`. Integration role: binary-tooling relevant because it maps a language builtin straight to an IR intrinsic.
