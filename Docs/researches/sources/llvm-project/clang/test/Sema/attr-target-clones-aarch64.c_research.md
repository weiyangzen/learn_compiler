# Research: sources/llvm-project/clang/test/Sema/attr-target-clones-aarch64.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-clones-aarch64.c`
Purpose: AArch64 multiversioning test for `target_clones`, including feature-string parsing, compatibility with `target_version`, redeclaration matching, duplicate/empty/default handling, first-use restrictions, `main` prohibition, and `priority=` parsing. Important symbols are `redecl*`, `redef*`, `dup*`, `mv_after_use`, and priority examples; risk is feature-list canonicalization and version deduplication across reordered strings.
