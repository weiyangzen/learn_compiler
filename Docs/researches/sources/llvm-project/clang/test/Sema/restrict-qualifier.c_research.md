# Research: sources/llvm-project/clang/test/Sema/restrict-qualifier.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/restrict-qualifier.c`
Modern C2y/C23-style positive version of array `restrict` behavior. It uses `_Generic` and function-type comparisons to show how `restrict` distributes through array typedefs, then rejects invalid function-pointer and non-pointer applications. Study alongside the pre-C23 compatibility variant.
