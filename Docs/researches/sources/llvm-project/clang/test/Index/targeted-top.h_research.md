# Research: sources/llvm-project/clang/test/Index/targeted-top.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-top.h`
Purpose: primary header for the targeted-deserialization suite. Important symbols are include guard `TARGETED_TOP_H`, nested include `targeted-nested1.h`, anonymous enum constant `VALUE`, `extern int TopVar`, typedef’d struct `Vector` with fields `x`, `y`, plus textually included `z`/`w`, and `static inline int vector_get_x(Vector)`. Integration role: PCH root used to test whether index queries can stay local to specific declarations or fields.
