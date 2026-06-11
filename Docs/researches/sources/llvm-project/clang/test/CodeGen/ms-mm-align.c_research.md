# Research: sources/llvm-project/clang/test/CodeGen/ms-mm-align.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-mm-align.c`
Purpose: verifies `_MM_ALIGN16` on a local variable from `<intrin.h>`. `test_mm_align16` must allocate `i` with `align 16`. Integration role is header macro/declspec expansion into stack alignment; risk is underaligned SSE locals.
