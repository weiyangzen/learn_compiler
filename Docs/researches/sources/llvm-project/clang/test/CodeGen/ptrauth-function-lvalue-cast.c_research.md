# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-function-lvalue-cast.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-lvalue-cast.c`
Purpose: baseline version of the previous test without type discrimination, ensuring no extra resigning is inserted. Important symbols are `fptr_t`, `cptr`, `fptr`, `test1`, `test2`; dependency is ptrauth call-site annotation without discriminator rewriting. Integration role: confirms the zero-discriminator path stays simple; risk is low but serves as contrast coverage.
