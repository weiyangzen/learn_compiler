# Research: sources/llvm-project/clang/test/CodeGenCXX/delete.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/delete.cpp`
Purpose: broad baseline delete-expression coverage for POD/non-POD objects, arrays, virtual destructors, global `::delete`, incomplete types, and size-optimized codegen. Important symbols span `t1/t3/t4`, `test0`..`test5`, class `X`, and array delete helpers; checks inspect null guards, destructor loops, cookie math, and global vs class delete selection. Risk: this file is central for delete lowering and very sensitive to optimizer-facing changes like branch omission under `-Oz`.
