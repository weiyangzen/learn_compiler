# Research: sources/llvm-project/clang/test/Sema/block-explicit-noreturn-type.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/block-explicit-noreturn-type.c`
Purpose: verifies that an explicitly-typed block must use a consistent return type across control paths. The single block in `f0` returns `float`, then incorrectly `double` and `SHORT`. Integration role: focused test for block literal return-type inference/conflict reporting.
