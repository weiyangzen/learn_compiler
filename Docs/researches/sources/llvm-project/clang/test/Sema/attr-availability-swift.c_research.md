# Research: sources/llvm-project/clang/test/Sema/attr-availability-swift.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-swift.c`
Purpose: validates Swift-specific availability attrs in C, including feature detection, AST presence, inheritance across redeclarations, and restriction to `unavailable`/`deprecated`. Important symbols are `noSwiftGlobal1/2/3` and the `FileCheck` expectations. Dependencies are `-ast-dump`, blocks mode, and Swift-availability feature support. Integration role: ensures Swift-facing availability metadata is represented without interfering with ordinary platform attrs. Risks/study notes: unsupported `introduced=5` is warned and dropped rather than stored.
