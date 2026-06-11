# Research: sources/llvm-project/clang/test/CodeGen/array-init.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/array-init.c`
Purpose: validates constant array initializer emission, especially visibility/linkage changes under `-fmerge-all-constants`, plus huge partially-initialized array layout. Important items are `a1/a2/a3` and the very large `big_char`, `big_char2`, `big_int` globals; the issue reference marks a regression around very large initializers. Integration-wise this is LLVM IR global emission from Clang initializers; risks are incorrect zerofill tails, wrong linkage class under constant merging, or integer-size overflow when materializing giant aggregate types.
