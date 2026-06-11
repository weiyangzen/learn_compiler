# Research: sources/llvm-project/clang/test/Sema/PowerPC/libbuiltins-ctype-powerpc64.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/libbuiltins-ctype-powerpc64.c`
Purpose: IR-level contract test for PowerPC64 libcall declarations and call sites to ctype/toupper/tolower functions. Important symbols are the function prototypes, `test(int x)`, and the `FileCheck` patterns for `signext`, `nounwind`, `willreturn`, and `memory(read)`. Role: ensures ABI and function-attribute lowering for standard libcalls, not sema diagnostics.
