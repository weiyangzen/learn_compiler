# Research: sources/llvm-project/clang/test/Sema/pragma-ms-alloc-text.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-ms-alloc-text.c`
MS extension test for `#pragma alloc_text` in C. It shows valid use on ordinary and `static` functions and rejects non-function symbols. Integration is simple pragma-to-function-section attachment; the main risk is over-accepting variables.
