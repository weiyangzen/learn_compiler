# Research: sources/llvm-project/clang/test/DebugInfo/Generic/lifetime-debuginfo-1.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/lifetime-debuginfo-1.c`
Purpose: checks lifetime markers in minimal debug modes do not disturb the return statement location. Key symbol is `f` returning `*p`. Integration is lifetime intrinsic insertion vs debug location stability; risk is epilogue line skew.
