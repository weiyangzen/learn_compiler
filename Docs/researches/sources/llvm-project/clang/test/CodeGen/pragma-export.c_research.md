# Research: sources/llvm-project/clang/test/CodeGen/pragma-export.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-export.c`
Purpose: tests z/OS `#pragma export` changing visibility/linkage of functions and variables declared before or after the pragma. Important symbols are `f0`, `f1`, `f2`, `t0`, globals `v0`, `v1`, `vd`, `local`, `l2`; dependencies are SystemZ z/OS target, `-fzos-extensions`, and default hidden visibility. Integration role: verifies pragma-driven symbol export policy in IR; risk is platform-specific and order-sensitive.
