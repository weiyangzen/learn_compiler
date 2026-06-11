# Research: sources/llvm-project/clang/test/CodeGen/attr-cleanup.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-cleanup.c`
Purpose: checks `cleanup` attribute execution ordering in nested `for` loops, with different CFG shape in C89 vs C99. Important symbols are `g`, `test_nested_for_loop_cleanup`, and `cleaner`. Integration role is scope-exit cleanup emission; risk is placing cleanup after subsequent statements or on the wrong loop-exit edge.
