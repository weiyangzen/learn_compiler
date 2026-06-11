# Research: sources/llvm-project/clang/test/CodeGen/attr-availability.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-availability.c`
Purpose: classic availability test for macOS deployment targets 10.4/10.5/10.6, distinguishing defined functions from declarations that should become `extern_weak`. Important symbols are `f0`, `f1`, `f2`, `f3`, and `test`. Integration role is deployment-target-aware linkage lowering; risk is treating available declarations as weak or vice versa.
