# Research: sources/llvm-project/clang/test/Sema/attr-retain.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-retain.c`
Purpose: tests `retain` subject rules and merging, especially on non-ELF targets where it is allowed for portability with `used`. Important symbols are retained globals, static locals, retained functions `f0`/`f1`/`f2`, and the `tentative` variable redeclaration chain; risk is subtle linkage/storage-duration filtering.
