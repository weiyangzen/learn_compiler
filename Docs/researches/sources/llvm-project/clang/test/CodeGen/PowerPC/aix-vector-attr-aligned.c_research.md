# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-vector-attr-aligned.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-vector-attr-aligned.c`
Purpose: alignment test for AIX vector globals and locals under explicit attributes; important symbols are `g32`, `g8`, typedef `UnderAlignedVI`, `TypedefedGlobal`, and locals `l32/l8`, with checks showing overalignment honored and underalignment of raw `vector int` locals/globals clamped to natural 16, except the typedef’d global preserving align 8; integration role is clarifying how attribute alignment interacts with vector natural alignment; risk/study note: the typedef case is the interesting corner.
