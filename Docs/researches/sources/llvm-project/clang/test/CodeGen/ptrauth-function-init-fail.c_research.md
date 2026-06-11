# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-function-init-fail.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-init-fail.c`
Purpose: negative test showing some static initializers involving arithmetic on authenticated function pointers are still rejected. Important symbols are `f` and global `pf`; dependencies are `-fptrauth-calls` on arm64e/AArch64. Integration role: documents a current frontend/codegen limitation with a required diagnostic; risk is intentional incompleteness rather than a regression target.
