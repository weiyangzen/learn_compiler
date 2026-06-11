# Research: sources/llvm-project/clang/test/CodeCompletion/tag.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/tag.c`
Purpose: checks tag-name completion in C with shadowing present. Important symbols are global `enum X`, `enum Y`, `struct Z`, `void X(void)`, and a local `enum X`; integration role is namespace/tag lookup during anonymous enum completion; risk is confusion between ordinary names and tag names.
