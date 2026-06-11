# Research: sources/llvm-project/clang/test/ASTMerge/function/test.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/function/test.c`
Merge harness checking two specific warnings (`f1`, `f3`) and matching them both in FileCheck output and `-verify` annotations. This documents AST merge’s function-signature compatibility rules, including that some differences are tolerated while others are not.
