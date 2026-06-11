# Research: sources/llvm-project/clang/test/CodeGen/redefine_extname.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/redefine_extname.c`
Purpose: tests Solaris `#pragma redefine_extname` on functions, variables, deferred redefinition with local name shadowing, static functions, and even builtin-declared `memcpy`. Important symbols are pragmas for `fake`/`real`, `name`/`alias`, `foo`/`bar`, `foo_static`, `test_memcpy`; dependency is Solaris triple and pragma support. Integration role: protects external symbol renaming logic and its scope limits; risk is declaration-order sensitive and can easily affect mangling/linkage.
