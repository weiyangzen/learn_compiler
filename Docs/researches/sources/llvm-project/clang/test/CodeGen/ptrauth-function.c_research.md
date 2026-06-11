# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-function.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function.c`
Purpose: basic ptrauth-calls lowering test for direct calls, indirect calls through function-returning pointers, and inline builtin-like function definitions. Important symbols are `test_call`, `test_direct_call`, `test_indirect_call`, `abort`, `test_direct_builtin_call`, inline `memcpy`, and `test_memcpy_inline`; dependencies are ptrauth call operand bundles. Integration role: baseline correctness check for authenticated calls without extra type-discrimination complexity; risk is low.
