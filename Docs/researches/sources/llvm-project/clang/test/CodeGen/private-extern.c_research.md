# Research: sources/llvm-project/clang/test/CodeGen/private-extern.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/private-extern.c`
Purpose: minimal Darwin test that `__private_extern__` on extern/defined constants becomes hidden IR visibility. Important symbols are `g0`, `g1`, and `f0`; dependency is default visibility with private extern override. Integration role: simple linkage/visibility regression; risk is low.
