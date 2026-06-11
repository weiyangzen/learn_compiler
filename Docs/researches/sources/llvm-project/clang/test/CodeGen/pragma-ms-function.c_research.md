# Research: sources/llvm-project/clang/test/CodeGen/pragma-ms-function.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-ms-function.c`
Purpose: tests `#pragma function` disabling builtin expansion for selected libc names by attaching `no-builtin-*` function attributes. Important symbols are `foo1`, `foo2`, `foo3`, declarations of `bar`, `memset`, `memcpy`, and `size_t`; dependency is `-fms-extensions`. Integration role: ensures pragma state affects later function bodies only and at the right granularity; risk is attribute-policy drift.
