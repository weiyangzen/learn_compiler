# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-late-parsed-off.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-late-parsed-off.c`
Purpose: minimal late-parsing dependency check for `counted_by_or_null`. `NEEDS_LATE_PARSING` causes the pre-count declaration to fail, while the reordered variant succeeds. Integration role: protects parser ordering for the nullable attribute independently of other `counted_by` tests. Study note: like the non-null version, it isolates identifier visibility only.
