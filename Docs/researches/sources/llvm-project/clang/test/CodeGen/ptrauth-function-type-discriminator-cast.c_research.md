# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-function-type-discriminator-cast.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-type-discriminator-cast.c`
Purpose: exercises casts among function pointers, `void*`, integers, and C++ member-held function pointers under type discrimination, checking correct resigning between discriminator domains. Important symbols are `f`, `f2`, `fptr`, `opaque`, `uintptr`, C++ `ptr_member`/`pm`, and functions `test_cast_*`, `test_call_lvalue_cast`; dependencies are `llvm.ptrauth.resign` and discriminator constants like `2712` and `18983`. Integration role: this is a central semantic test for type-based ptrauth conversions; risk is high because it depends on exact discriminator policy and null-handling CFG.
