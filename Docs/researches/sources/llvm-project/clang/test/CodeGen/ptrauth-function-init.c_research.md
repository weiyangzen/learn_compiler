# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-function-init.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-init.c`
Purpose: checks ptrauth-aware initialization of function-pointer values derived from arithmetic on `&f`, both for local variables and C++ globals initialized via constructors. Important symbols are `f`, `t1`, and in C++ mode `fp`; dependencies are `-fptrauth-calls`, `-fptrauth-intrinsics`, and C versus C++ static initialization rules. Integration role: protects constant-versus-dynamic initialization policy and correct use of `ptrauth(...)` constants; risk is language-mode dependent.
