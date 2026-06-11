# Research: sources/llvm-project/clang/test/Preprocessor/pragma-missing-string-token.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/pragma-missing-string-token.c`
Purpose: module/preprocessor regression where a missing module-provided macro string token is used in `_Pragma`. Important setup builds a PCM from a module map containing headers `a.h` and `b.h`, deletes `b.h`, then preprocesses a test that uses `SUB` inside `_Pragma(SUB)` and `TEST(SUB)`. Integration role: checks failure recovery still leaves later ordinary macro expansion (`int a = TEST(SUB);`) in output and reports exactly one error. Study note: this is about module-loaded macro availability and `_Pragma` parsing under missing-header conditions.
