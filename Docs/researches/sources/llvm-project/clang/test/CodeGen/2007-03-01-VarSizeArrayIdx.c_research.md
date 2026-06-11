# Research: sources/llvm-project/clang/test/CodeGen/2007-03-01-VarSizeArrayIdx.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-03-01-VarSizeArrayIdx.c`
Purpose: verifies VLA indexing emits multiplication for row strides. Key function is `foo(int w, float A[][w], int g, int h)` with grep for `mul`.
