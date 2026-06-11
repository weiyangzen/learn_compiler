# Research: sources/llvm-project/clang/test/CodeGen/dominating-store-to-return.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/dominating-store-to-return.c`
Purpose: checks return-slot initialization and optional lifetime intrinsic emission for dead locals. `main` allocates `foo` and `foo2` then returns immediately; risk is incorrect lifetime insertion around never-used allocas.
