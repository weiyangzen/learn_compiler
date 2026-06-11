# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-function-lvalue-cast-disc.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-lvalue-cast-disc.c`
Purpose: tests ptrauth resigning when casting between data pointers and function pointers with function-pointer type discrimination enabled. Important symbols are `fptr_t`, globals `cptr`, `fptr`, `vptr`, and functions `test1`, `test2`, `test4`, `test5`; dependencies are `llvm.ptrauth.resign` and discriminator value `18983`. Integration role: covers lvalue cast semantics where the effective authentication domain changes; risk is subtle and highly ptrauth-specific.
