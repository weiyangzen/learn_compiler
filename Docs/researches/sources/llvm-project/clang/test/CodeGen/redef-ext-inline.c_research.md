# Research: sources/llvm-project/clang/test/CodeGen/redef-ext-inline.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/redef-ext-inline.c`
Purpose: basic GNU89 test for redefining an `extern inline` function with a later non-inline definition. Important symbols are `f1` and `f3`; dependency is `-std=gnu89` inline semantics. Integration role: catches linkage/definition handling for legacy C inline rules; risk is low but standards-mode sensitive.
