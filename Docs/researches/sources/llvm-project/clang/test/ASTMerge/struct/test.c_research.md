# Research: sources/llvm-project/clang/test/ASTMerge/struct/test.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/struct/test.c`
Merge harness expecting 20 warnings across record definitions and external variables. It is one of the strongest specs for AST merge record comparison, especially for anonymous nested aggregates where path-sensitive note text includes synthesized unnamed-type locations.
